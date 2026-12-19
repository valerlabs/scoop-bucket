# Valer Labs Scoop Bucket

Official [Scoop](https://scoop.sh/) bucket for Valer Labs Windows tools.

## Install CleanPlate AI (DaVinci Resolve OpenFX)

```powershell
scoop bucket add valerlabs https://github.com/valerlabs/scoop-bucket
scoop install valerlabs/cleanplate-ai
```

After extracting, run `Install_Portable_OFX.cmd` inside the installed app folder as Administrator to register `CleanPlateAI.ofx.bundle` for DaVinci Resolve (Free or Studio), then restart Resolve.

- Product homepage: https://cleanplate.valerlabs.com/
- Releases & SHA-256 checksums: https://github.com/valerlabs/cleanplate-ai-openfx/releases
- PAD XML feed: https://cleanplate.valerlabs.com/pad.xml
- Support: `support@valerlabs.com`

> Free trial outputs 4K watermarked preview frames. 100% offline local C++17 processing with zero cloud uploads.
