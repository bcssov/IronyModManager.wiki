
This page answers common questions about load order, conflict solver behavior, mod metadata, Linux/macOS issues, updates, and troubleshooting.

---

### 1. Load Order & Mod Manager Behavior

### Q: What load order does Irony use?
Irony uses the same load order as the **Paradox Launcher v2**.  
Changes you make in Irony are applied directly to the game’s mod registry in a launcher-compatible format.

---

### Q: What happens if a configured mod source becomes unavailable?
Irony does not treat a filesystem, permission, or provider failure as proof that all mods disappeared. It preserves the last known-good mod and collection state and places only the affected game in a protected state so unsafe changes cannot be written.

Fix the unavailable source or permissions, then restart Irony. Changing the game’s **Data / User Directory** or **Custom Mod Directory** in Options also triggers controlled validation before operations resume. Irony does not request elevation or introduce a UAC workflow.

Individual unavailable collection members remain as disabled placeholders rather than being silently removed. See [Collection Mods](Collection-Mods#missing-or-unavailable-mods).

---

### Q: Does drag-and-drop support multiple items?
Not yet. Multi-select drag-and-drop is planned.  
You can track the feature request here:  
[https://github.com/bcssov/IronyModManager/issues/12](https://github.com/bcssov/IronyModManager/issues/12)

---

### Q: I modified the collection — how do I clean up the patch mod?
You don't need to do anything manually.

- If you rerun the **Conflict Solver**, Irony will automatically clean outdated patch entries.  
- You can also temporarily disable or delete the patch mod inside the **Collection Mods** panel.

---

### 2. Conflict Solver & Merging

### Q: The conflict solver is missing for my game — why?
Only **Stellaris** has full conflict solver support.

- **HOI4** supports **Analysis Only** mode  
- All other supported games use merging only  

See the **Supported Games** page for details.

---

### Q: Editing some conflicts is difficult. Any tips?
Some definitions are extremely complex.  
You can configure an external merge tool in **Options → External Editor** (e.g., WinMerge, KDiff, VS Code) and use:

**Right-click → External Merge**

The external tool will open the virtual definition and allow full editing.

---

### 3. Mod Metadata & Invalid Definitions

### Q: Irony reports "invalid definitions". Is this a problem?
Invalid definitions are detected using CWTools.  
They usually indicate malformed syntax or unsupported structures in a mod.

You can:

- Inspect errors in the **Invalid** folder inside Conflict Solver  
- Provide custom overrides via **Custom Patches**  
- Fix your own mods directly  

If you believe Irony incorrectly flagged something, you can report it.

---

### Q: My mod is flagged incorrectly. Can I tell Irony to ignore a file?
Yes. Inside the file, add one of the following comments on a line by itself:

```
### Dear Irony please fallback to simple parser
```

or

```
### Irony this is a placeholder file please ignore it
```

or specify placeholder IDs:

```
### Irony these are placeholder objects please ignore them: id1,id2
```

These prevent the definition from being used in conflict evaluation.

---

### 4. Linux, macOS & Technical Environment

### Q: Irony does not detect Stellaris (or another game) on Linux.
Some distros do not set `XDG_DATA_HOME`.  
Irony depends on this path to locate Paradox game directories.

Setting this variable or launching the game once usually resolves the problem.

---

### Q: Irony freezes or shows black windows on Linux.
Possible causes:

- Avalonia UI bugs on certain distros  
- Wayland incompatibility  
- Tooltips causing UI deadlocks  

You can fix this by editing `appSettings.json`:

```
"Tooltips": { "Disable": true }
```

Or enable Wayland support:

```
"LinuxOptions": { "DisplayServer": "wayland" }
```

Ensure `xwayland` is installed if using X11 fallback.

---

### Q: How do I install and update Irony on macOS?
The recommended download is `IronyModManager-osx-x64-app.tar.gz`. Extract it using a method that preserves Unix executable permissions, then open `IronyModManager.app` from Finder. The bundle is an unsigned, unnotarized convenience bundle—not a native installer—so macOS may require its normal approval flow for downloaded unsigned software. The 1.28 bundle has been verified to launch from Finder on macOS 11.

The portable fallback is `osx-x64.zip`. Extract it, open Terminal in the extracted directory, and run:

```
chmod +x IronyModManager
./IronyModManager
```

Irony still checks for updates on macOS, but installation is manual. When an update is available, select **Open Release Page**, download the preferred macOS build, and replace the existing copy. Irony does not run the downloaded updater helper on macOS.

For older launch troubleshooting, see [issue #119](https://github.com/bcssov/IronyModManager/issues/119).

---

### Q: I run out of RAM when exporting/merging on macOS.
macOS has a very low `ulimit` (256), limiting how many file handles Irony can use.

Workaround:

1. Copy `appSettings.json` → `appSettings.override.json`  
2. Set `"UseFileStreams": true` under `"OSXOptions"`  
3. Open Terminal → run:  
   `ulimit -n 200000`  
4. Launch Irony via Terminal:  
   `./IronyModManager`

You must repeat step 3 for each Terminal session unless you make the limit permanent.

---

### 5. Updates & Crashes

### Q: Irony crashes unexpectedly or an update fails.
Most commonly caused by:

- Antivirus blocking Irony  
- Incomplete downloads  
- System-level restrictions  

Digitally signed binaries would prevent false positives, but code signing is expensive.

On macOS, automatic update installation is intentionally unavailable; use **Open Release Page** and replace the application manually.

---

### Q: Irony shows blank, transparent, or unresponsive windows on Windows.
Rare Windows rendering failures can leave Irony windows blank, transparent, or unresponsive. Irony 1.28 improves automatic rendering recovery for this failure class, but validation on the originally affected systems is still pending.

If the problem persists, WGL remains available as a compatibility and diagnostic fallback. Copy `appSettings.json` to `appSettings.override.json`, then set:

```json
"WindowsOptions": {
  "UseWgl": true
}
```

Restart Irony after changing the setting. Leave WGL at its default unless this fallback is needed.

---

### Q: Irony is crashing on startup on Windows.
Install the Microsoft Visual C++ 2017 Redistributable:

- x86: [https://aka.ms/vs/16/release/vc_redist.x86.exe](https://aka.ms/vs/16/release/vc_redist.x86.exe)
- x64: [https://aka.ms/vs/16/release/vc_redist.x64.exe](https://aka.ms/vs/16/release/vc_redist.x64.exe)

---

### 6. Workshop & Distribution Behavior

### Q: Can Irony upload mods to the Steam Workshop?
No. Irony is a mod manager and conflict solver only.  
It cannot upload or publish Workshop mods.

---

### Q: How do I "freeze" my game state?
Options:

1. **Merge → Compress**  
2. **Merge → Basic**  
3. Duplicate a collection → **Export → Whole Collection** → re-import later  

This ensures all mods exist locally in their exact state.

---

### 7. Wayland / Linux Issues

### Q: Irony shows only a black window under Wayland.
Fix options:

1. Install **xwayland**  
2. Change `"DisplayServer"` to `"wayland"` or `"auto"` in `appSettings.json`

---

### Q: Is there a Wayland-ready package in my distro’s repository?
Some distros (e.g., Arch) offer community packages like `irony-mod-manager-bin`,  
but they are **not officially maintained**.  
Report issues to the package maintainers, not Irony.

---

### Summary

The FAQ covers common questions about load order, conflicts, metadata, Linux/macOS issues, updates, and mod management behavior.  
If something is not covered here, check GitHub Discussions or open a new issue.
