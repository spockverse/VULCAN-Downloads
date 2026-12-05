<p align="center">
  <img src="assets/vulcan-banner.svg" alt="VULCAN by SPOCK" width="960">
</p>

<h1 align="center">VULCAN for Windows</h1>

<p align="center">Turn an image into an animated 3D preview. Shape its depth, adjust the lighting, and refine the background cutout.</p>

<p align="center">
  <a href="https://github.com/spockverse/spockverse-VULCAN-Downloads/releases/latest"><strong>Download for Windows</strong></a>
  &nbsp;·&nbsp;
  <a href="#install-on-windows">Installation</a>
  &nbsp;·&nbsp;
  <a href="#make-your-first-3d-preview">Quick start</a>
</p>

## Install on Windows

1. Open the [latest release](https://github.com/spockverse/spockverse-VULCAN-Downloads/releases/latest).
2. Under **Assets**, download **`VULCAN-Setup.exe`**.
3. Open the installer from your **Downloads** folder and follow the setup prompts.
4. After setup finishes, open **VULCAN by SPOCK** from the Windows Start menu.

## Make your first 3D preview

1. Drag an image into **Import**, select **Browse…**, or press **Ctrl+O**. Start with a transparent PNG or an image with a plain background.
2. Adjust **Extrusion depth** to control how thick the shape looks. Use the speed menu or **Pause** to inspect the rotating preview.
3. If the background still shows, enable **Background cutout**. Adjust **Tolerance** to remove more of the background, **Edge softness** to smooth the outline, and **Spill suppression** to reduce leftover background color around the edges. Use **Show cutout** and **Show original** to compare.

## Verify your download

To check that the file matches the published installer, run this command in PowerShell from the folder containing the download. Compare the result with the SHA-256 in the [release notes](https://github.com/spockverse/spockverse-VULCAN-Downloads/releases/latest).

```powershell
Get-FileHash .\VULCAN-Setup.exe -Algorithm SHA256
```

## Need help?

[Open an issue](https://github.com/spockverse/spockverse-VULCAN-Downloads/issues/new) with your Windows version and the exact message or step where you got stuck.
