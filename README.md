<p align="center">
  <img src="assets/vulcan-banner.svg" alt="VULCAN by SPOCK" width="960">
</p>

<h1 align="center">VULCAN for Windows</h1>

<p align="center">Turn an image into an animated 3D preview. Shape its depth, adjust the lighting, and refine the background cutout.</p>

<p align="center">
  <a href="https://github.com/spockverse/spockverse-VULCAN-Downloads/releases/tag/v0.1.1"><strong>Windows Preview Release</strong></a>
  &nbsp;·&nbsp;
  <a href="#install-on-windows">Installation</a>
  &nbsp;·&nbsp;
  <a href="#make-your-first-3d-preview">Quick start</a>
</p>

## About VULCAN

VULCAN by SPOCK is a Windows app for making animated 3D graphics from still images. Import an image, adjust its extrusion depth and lighting, then preview the rotation and export an animated GIF. Background cutout controls help isolate subjects from plain backgrounds.

## Screenshots

![VULCAN 3D preview with an imported heart image and GIF export controls](assets/vulcan-3d-preview.png)

*3D preview with adjustable extrusion depth, lighting, and rotation speed.*

![VULCAN new project screen with the image import area](assets/vulcan-new-project.png)

*Start a new project by dragging in an image or selecting **Browse…**.*

## Install on Windows

1. Download [`VULCAN-Setup.exe`](https://github.com/spockverse/spockverse-VULCAN-Downloads/releases/download/v0.1.1/VULCAN-Setup.exe). If your browser asks where to save it, choose **Downloads**.
2. Open **`VULCAN-Setup.exe`** and follow the setup prompts.
3. After setup finishes, open **VULCAN by SPOCK** from the Windows Start menu.

## Make your first 3D preview

1. Drag an image into **Import**, select **Browse…**, or press **Ctrl+O**. Start with a transparent PNG or an image with a plain background.
2. Adjust **Extrusion depth** to control how thick the shape looks. Use the speed menu or **Pause** to inspect the rotating preview.
3. If the background still shows, enable **Background cutout**. Adjust **Tolerance** to remove more of the background, **Edge softness** to smooth the outline, and **Spill suppression** to reduce leftover background color around the edges. Use **Show cutout** and **Show original** to compare.

## Verify your download

To check that the file matches the published installer, run this command in PowerShell from the folder containing the download. Compare the result with the expected SHA-256 below.

```powershell
Get-FileHash .\VULCAN-Setup.exe -Algorithm SHA256
```

**Expected SHA-256**

```text
b851b78e4f05d7ce2ba656062c645ada243e27842586776ec49a033ac6281647
```

## Need help?

[Open an issue](https://github.com/spockverse/spockverse-VULCAN-Downloads/issues/new) with your Windows version and the exact message or step where you got stuck.
