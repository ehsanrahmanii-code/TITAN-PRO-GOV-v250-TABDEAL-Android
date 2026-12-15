# TITAN PRO GOV v2.5.0 TABDEAL LIVE — Android APK

TITAN PRO GOV **v2.5.0 TABDEAL LIVE** as a **self-contained Android APK**.

- Full modular Flask engine (numpy, pandas, flask, waitress) bundled via **Chaquopy**
- Data locked to **Internal Storage / ZZZ**
- Analysis-only crypto multi-timeframe dashboard
- **New neon icon** (bright cyan T glow)

## Build APK

1. Upload `TITAN_PRO_GOV_v2_5_0_TABDEAL_LIVE.zip` to the **root** of this repository
2. Go to **Actions** → **Build Titan PRO GOV v2.5 TABDEAL APK** → **Run workflow**
3. Wait ~15–25 min
4. Download the APK from **Artifacts** or the **Release**

## Install

1. Uninstall any previous Titan app
2. Install the APK
3. Grant **All files access** (Android 11+)
4. Wait 30–90 seconds for the engine to boot
5. Data & logs appear in `/storage/emulated/0/ZZZ/`

## Source

The original Python source is unpacked from the ZIP into `app/src/main/python/` by the workflow.
