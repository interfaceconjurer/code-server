# Code-Server Build Guide

This guide documents the complete workflow for modifying patches and building code-server from source.

## Prerequisites

- Node.js 22
- `quilt` installed: `brew install quilt` (optional, we use `patch` command instead)
- Git submodules initialized: `git submodule update --init`

## Overview

Code-server uses a patch-based system to modify the upstream VS Code codebase:

- Upstream VS Code lives in `lib/vscode/` (git submodule)
- Patches are in `patches/*.diff`
- Patches must be applied to `lib/vscode/` before building
- Build output goes to `lib/vscode-reh-web-linux-x64/`

## Complete Build Process

### Step 1: Modify Patches (if needed)

Edit the patch files in `patches/` directory. For example, to disable the walkthrough auto-open:

```diff
# In patches/integration.diff, add this line:
const productConfiguration: Partial<Mutable<IProductConfiguration>> = {
    codeServerVersion: this._productService.codeServerVersion,
+   openToWelcomeMainPage: true,
    embedderIdentifier: 'server-distro',
```

**Important:** When adding lines to a patch:

- Update the hunk header count (e.g., `@@ -333,6 +333,8 @@` means 8 new lines instead of 6)
- Adjust line numbers in subsequent patches that touch the same file (e.g., `base-path.diff`)

### Step 2: Clean the Submodule

Reset `lib/vscode/` to a clean state:

```bash
cd lib/vscode
git restore .
git clean -fd
cd ../..
```

**Verification:**

```bash
cd lib/vscode && git status
# Should show: "nothing to commit, working tree clean" (plus untracked files OK)
```

### Step 3: Apply Patches

Apply all patches from the root directory:

```bash
cd /Users/j.wright/git-repos/code-server

for patch_file in $(cat patches/series); do
  echo "Applying $patch_file..."
  patch -p1 < "patches/$patch_file" || { echo "Failed on $patch_file"; break; }
done
```

**Verification:**

```bash
# Check that your specific change is in the source
grep -A3 "const productConfiguration" lib/vscode/src/vs/server/node/webClientServer.ts

# Should show your added line (e.g., openToWelcomeMainPage: true)
```

### Step 4: Build VS Code (20-60 minutes)

```bash
VERSION=0.0.0 npm run build:vscode
```

**What happens:**

- Compiles TypeScript (~5-10 min)
- Minifies and bundles (~10-20 min)
- Builds extensions (~5-10 min)
- Output: `lib/vscode-reh-web-linux-x64/`

**Monitor progress:**

```bash
# In another terminal:
tail -f ci/build/build-vscode.log  # if you redirect output
```

**Success indicator:**

```
[HH:MM:SS] Finished 'vscode-reh-web-linux-x64-min' after XX min
```

### Step 5: Create Symlink ⚠️ REQUIRED BEFORE STARTING SERVER

Code-server expects files in `lib/vscode/out/` but the build outputs to `lib/vscode-reh-web-linux-x64/out/`:

```bash
cd lib/vscode
rm -rf out  # Remove if it exists
ln -s ../vscode-reh-web-linux-x64/out out
cd ../..
```

**⚠️ CRITICAL:** This symlink MUST exist before starting the server, or you'll get:

```
Cannot find module '/Users/.../lib/vscode/out/server-main.js'
```

**Verification:**

```bash
ls -la lib/vscode/out
# Should show: out -> ../vscode-reh-web-linux-x64/out

# Verify the target file is accessible:
ls -la lib/vscode/out/server-main.js
# Should show the file with size ~1MB
```

### Step 6: Build Code-Server Wrapper (instant)

```bash
npm run build
```

**What happens:**

- Compiles TypeScript for the Node.js wrapper
- Adds shebang to `out/node/entry.js`
- Output: `out/node/entry.js`

**Verification:**

```bash
ls -lh out/node/entry.js
head -1 out/node/entry.js  # Should show: #!/usr/bin/env node
```

### Step 7: Start the Server

**⚠️ IMPORTANT:** Ensure the symlink from Step 5 exists before starting!

```bash
pkill -9 node  # Stop any running instances

/Users/j.wright/git-repos/code-server/out/node/entry.js \
  --bind-addr 127.0.0.1:8080 \
  > /tmp/code-server.log 2>&1 &

# Check it's running:
lsof -i :8080
tail -10 /tmp/code-server.log
```

**If you see module errors:** The symlink is missing. Go back to Step 5!

**Success indicator:**

```
[YYYY-MM-DDTHH:MM:SS.sssZ] info  HTTP server listening on http://127.0.0.1:8080/
```

### Step 8: Test in Browser

1. **Clear browser storage** (or use Incognito: Cmd+Shift+N)
   - Open DevTools (F12)
   - Application tab → Clear site data

2. **Navigate to:** http://127.0.0.1:8080

3. **Login** with password from `~/.config/code-server/config.yaml`

4. **Verify your change:**
   - For `openToWelcomeMainPage: true`: Should show Getting Started page, NOT auto-open the interactive walkthrough

## Quick Reference

### Full Build from Scratch

```bash
cd /Users/j.wright/git-repos/code-server

# 1. Clean submodule
cd lib/vscode && git restore . && git clean -fd && cd ../..

# 2. Apply patches
for patch_file in $(cat patches/series); do
  patch -p1 < "patches/$patch_file" || break
done

# 3. Verify patches applied
grep "openToWelcomeMainPage" lib/vscode/src/vs/server/node/webClientServer.ts

# 4. Build VS Code (20-60 min)
VERSION=0.0.0 npm run build:vscode

# 5. Create symlink (REQUIRED - do this before starting server!)
cd lib/vscode && rm -rf out && ln -s ../vscode-reh-web-linux-x64/out out && cd ../..
ls -la lib/vscode/out/server-main.js  # Verify symlink works

# 6. Build wrapper
npm run build

# 7. Start server
pkill -9 node
./out/node/entry.js --bind-addr 127.0.0.1:8080 > /tmp/code-server.log 2>&1 &

# 8. Check logs
tail -f /tmp/code-server.log
```

### Rebuild After Source Changes

If you manually edit `lib/vscode/src/**` files (NOT recommended, edit patches instead):

```bash
# Rebuild only VS Code (faster, ~10-30 min)
VERSION=0.0.0 npm run build:vscode

# Rebuild wrapper
npm run build

# Restart
pkill -9 node && ./out/node/entry.js --bind-addr 127.0.0.1:8080 &
```

## Common Issues

### "Cannot find module '/Users/.../lib/vscode/out/server-main.js'"

**Problem:** Browser shows this error, or server won't start properly

**Solution:** The symlink is missing or broken (Step 5):

```bash
cd /Users/j.wright/git-repos/code-server/lib/vscode
rm -rf out
ln -s ../vscode-reh-web-linux-x64/out out

# Verify it worked:
ls -la out/server-main.js
```

Then restart the server:

```bash
pkill -9 node
/Users/j.wright/git-repos/code-server/out/node/entry.js --bind-addr 127.0.0.1:8080 &
```

### "File not found" errors in browser

**Problem:** Server logs show missing files like `workbench.css`, `nls.messages.js`

**Solution:** Same as above - the symlink is missing or broken:

```bash
cd lib/vscode && rm -rf out && ln -s ../vscode-reh-web-linux-x64/out out
```

### Patches fail to apply

**Problem:** `patch` command shows "Hunk failed" or "already applied"

**Solution:** Clean the submodule first:

```bash
cd lib/vscode && git restore . && git clean -fd && cd ../..
```

### Build seems stuck

**Problem:** No output for several minutes during compilation

**Solution:** This is normal! TypeScript compilation can take 10+ minutes with no output. Check CPU usage:

```bash
ps aux | grep gulp  # Should show high CPU usage
```

### Wrong behavior after rebuild

**Problem:** Changes don't seem to take effect

**Solution:** Clear browser storage completely:

- Use Incognito window, OR
- DevTools → Application → Clear site data → Clear all → Close tab → Open new tab

## Build Times

- **Clean build:** 50-60 minutes (first time)
- **Incremental build:** 20-30 minutes (if most files unchanged)
- **Wrapper build:** < 5 seconds
- **Total:** Plan for ~1 hour for full clean build

## File Structure

```
code-server/
├── patches/              # Patch files to modify VS Code
│   ├── series           # Order of patch application
│   ├── integration.diff # Main integration patch
│   └── *.diff          # Other patches
├── lib/
│   ├── vscode/          # Git submodule (upstream VS Code)
│   │   ├── out/        # Symlink → ../vscode-reh-web-linux-x64/out
│   │   └── src/        # Source code (patches applied here)
│   └── vscode-reh-web-linux-x64/  # Build output
│       ├── out/        # Compiled JS
│       ├── node        # Node binary
│       └── product.json
├── out/
│   └── node/
│       └── entry.js    # Code-server wrapper entry point
└── BUILD_GUIDE.md      # This file
```

## Notes

- Always edit **patches**, not `lib/vscode/` files directly
- `lib/vscode/` is reset on each build cycle
- The symlink at `lib/vscode/out` is required and persistent
- Build times vary based on hardware (M1/M2 Macs are faster)
