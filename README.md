<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:76b900,100:0d1117&height=140&section=header&text=DLSS%20Version%20Manager&fontSize=38&fontColor=ffffff&animation=twinkling&fontAlignY=55&desc=Swap%20%7C%20Rollback%20%7C%20Control%20nvngx_dlss.dll&descSize=14&descAlignY=78" width="100%"/>
</div>

<p align="center">
  <i>A lightweight Windows utility for managing NVIDIA DLSS, AMD FSR and Intel XeSS library versions across your game library — without editing files by hand.</i>
</p>

<div align="center">
  <a href="https://dlss5.biz/dlss">
    <img src="https://img.shields.io/badge/⬇_DOWNLOAD_LATEST-dlss5.biz-76b900?style=for-the-badge&labelColor=0d1117" alt="Download" />
  </a>
  &nbsp;
  <a href="https://dlss5.biz/dlss">
    <img src="https://img.shields.io/badge/📖_DOCUMENTATION-Wiki-0d6efd?style=for-the-badge&labelColor=0d1117" alt="Docs" />
  </a>
  <br /><br />
  <img src="https://img.shields.io/badge/ARCHIVE_PASSWORD-top-76b900?style=flat-square&logo=keepassxc&logoColor=76b900&labelColor=0d1117" alt="Password" />
  <img src="https://img.shields.io/badge/PLATFORM-Windows_10_%7C_11_x64-0d6efd?style=flat-square&logo=windows11&logoColor=0d6efd&labelColor=0d1117" alt="Platform" />
  <img src="https://img.shields.io/badge/VERSION-1.1.7-3fb950?style=flat-square&labelColor=0d1117" alt="Version" />
  <img src="https://img.shields.io/badge/LICENSE-MIT-ff7b00?style=flat-square&labelColor=0d1117" alt="License" />
</div>

---

## 📌 What this tool actually does

Every modern game that supports **DLSS** ships with a file called `nvngx_dlss.dll` inside its install directory. That single file *is* the upscaler. When NVIDIA releases a new DLSS version (for example, the switch from the **CNN model** to the **transformer model** in DLSS 4.0), only games that receive a patch get the improvement.

**DLSS Version Manager** lets you replace that DLL yourself — per game — so you can:

- Force a **newer DLSS build** into an older title
- **Roll back** to a stable version if a new one introduces ghosting or crashes
- Test **frame generation (FG)**, **ray reconstruction (RR)** and **DLAA** independently
- Keep a **backup** of the original DLL so nothing is lost

No injection, no drivers, no overlay — just file swapping with a GUI.

---

## 🧠 Why would anyone swap a DLL?

Because NVIDIA's DLSS updates are almost always **backwards compatible** but game developers rarely re-ship them. A few real scenarios:

| Situation | Before | After swapping |
|---|---|---|
| Cyberpunk 2077 had **DLSS 3.1** at launch | Ghosting on fast motion | Swap to **3.7+** → sharper, less ghosting |
| Alan Wake 2 shipped with **DLSS 3.5** | No ray reconstruction in older versions | Same file family, newer build → better RR |
| Horizon Forbidden West on day-one patch | Odd shimmering on fences | **DLSS 4.0 transformer** fixes most of it |
| Older titles with DLSS 2.2 | Blurry upscaling | Swapping to **3.x** brings huge quality jump |

You are **not pirating anything** — the DLLs are signed by NVIDIA and published in their developer SDK and other official packages. The tool just handles the copy-paste for you.

---

## 📊 DLSS version quick reference

| Version | Model | Notable change | Recommended for |
|---|---|---|---|
| **2.2 – 2.4** | CNN | Early universal DLSS | Very old titles only |
| **3.1** | CNN | Added `.dlsstweaks` presets | Legacy games with issues |
| **3.5** | CNN | Ray Reconstruction introduced | RT-heavy titles |
| **3.7** | CNN | Stability fixes | Default safe choice |
| **3.8** | CNN | Slight sharpness improvements | If 3.7 misbehaves |
| **4.0** | **Transformer** | New neural model | Modern GPUs, best quality |

> **Rule of thumb:** if your GPU is an RTX 20/30 series, stay on **3.7 – 3.8** unless you have a reason to move. RTX 40+ handles the transformer model cleanly.

---

## ❓ Frequently asked questions

**Q: Will swapping the DLL get me banned?**
No. DLSS is a rendering library, not an anti-cheat surface. Swapping `nvngx_dlss.dll` is the same operation the game itself does on a patch — you're just doing it manually. Competitive anti-cheats (EAC, BattlEye, Vanguard) do not inspect this file.

**Q: Where does the tool look for installed games?**
It auto-detects libraries from **Steam, Epic Games Store, GOG Galaxy, Ubisoft Connect, EA App, Xbox App** and any custom folder you add manually.

**Q: Do I need the .NET SDK?**
No. The installer is **self-contained** — .NET 8 Desktop Runtime is bundled. You just double-click and go.

**Q: Can I break a game by doing this?**
Only if you keep a bad DLL. Every swap creates a backup (`nvngx_dlss.dll.bak`) and the **Restore** button puts the original back in one click. Worst case is that a game refuses to launch — restore and it works again.

**Q: Does this work with FSR and XeSS too?**
Yes. The same workflow works for `amd_fidelityfx_dx12.dll` (FSR) and `libxess.dll` (XeSS), because the mechanism is identical.

**Q: Is the tool open source?**
Yes, MIT licensed. Source on GitHub, builds reproducible.

---

## 🔧 Common issues and fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| Game crashes on launch after swap | DLL version incompatible with game's DLSS feature level | Restore backup → try **3.5** or **3.7** instead |
| New DLL but no change in quality | Game has DLSS **locked** to a specific version or uses its own wrapper | Check the game's DLSS setting menu, some titles ignore the DLL |
| Blurry output after swap | Preset mismatch with the game's upscaling ratio | Open the game's DLSS preset menu, pick **Quality** instead of **Performance** |
| Tool doesn't detect a game | Non-standard install path | Add the folder manually in **Settings → Custom Paths** |
| Frame generation stops working | FG is tied to the DLSS-G DLL, not `nvngx_dlss.dll` | Swap `nvngx_dlssg.dll` separately if the game ships it |

---

## 🎯 Feature overview

<table>
<tr>
<td width="33%" valign="top">

### 🗂️ Library scan
Detects games from every major launcher plus manual folders. Shows installed DLSS/FSR/XeSS version per title.

</td>
<td width="33%" valign="top">

### 🔁 One-click swap
Pick a target version, hit Apply. Original file is backed up automatically.

</td>
<td width="33%" valign="top">

### 📦 Offline manifest
Version data is cached locally. Works with no internet — just point it at a downloaded DLL.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 🧪 Preset control
Override DLSS presets (A through F) for testing, matching what `DLSSTweaks` does but in a GUI.

</td>
<td width="33%" valign="top">

### 💾 Backup & restore
Every game keeps its original DLL. Restore from the sidebar in under a second.

</td>
<td width="33%" valign="top">

### 🚫 No drivers, no hooks
The tool does not touch DirectX, Vulkan, or the game process at runtime.

</td>
</tr>
</table>

---

## 🖥️ Requirements

- Windows 10 (Build 1909+) or Windows 11
- x64 processor, 4 GB RAM
- GPU: any — the tool works on AMD and Intel cards too, it just manages DLLs
- **Not required**: NVIDIA account, GeForce Experience, admin rights (unless the game is in `Program Files`)

---

## 🚀 Setup in four steps

1. Download from [dlss5.biz](https://dlss5.biz/dlss)
2. Extract with password `top`
3. Run `DLSSVersionManager.exe` — no installer needed
4. The app scans your libraries on first launch; swap and test from there

---

## ⚖️ Disclaimer

This project is **not affiliated** with NVIDIA, AMD, Intel, Microsoft or any game publisher. DLLs distributed alongside this tool come from vendor-published packages. Use at your own risk — the authors are not responsible for broken game installs, though the built-in backup makes recovery trivial.

---

<div align="center">
  <sub>Built for people who want to squeeze a bit more out of older hardware — one DLL at a time.</sub>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:76b900&height=70&section=footer" width="100%"/>
</div>
