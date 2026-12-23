# Brand & Logo System

This document defines the canonical brand kit, window icon wiring, and logo standards for **DCM Android Toolkit**.

## Source of Truth (`assets/brand/`)

| Asset | Purpose | Where Referenced |
| :--- | :--- | :--- |
| `assets/brand/dcm-appicon.png` | `180×180` rounded squircle app/window icon | `qt_app.setWindowIcon(...)` in `dcm_android_toolkit.py` |
| `assets/brand/dcm-favicon-static.png` | `64×64` static PNG icon | Available in `assets/brand/` |
| `assets/brand/dcm-android-toolkit-logo-horizontal.svg` | Horizontal animated `DCM ANDROID TOOLKIT` wordmark (**dark** theme) | Available in `assets/brand/` for dark surfaces |
| `assets/brand/dcm-android-toolkit-logo-horizontal-on-light.svg` | Horizontal animated `DCM ANDROID TOOLKIT` wordmark (**light** theme) | Available in `assets/brand/` for light surfaces |
| `assets/brand/dcm-android-toolkit-logo-stacked.svg` / `-on-light.svg` | Stacked vertical variants for narrow or splash placements | Available in `assets/brand/` |
| `assets/brand/dcm-logo.svg`, `dcm-avatar.*`, `dcm-avatar-static.*`, `dcm-favicon.png`, `dcm-og-card.png` | Shared base DCM brand kit | `assets/brand/` |

## Developer Rules

- Resolve brand asset paths relative to `Path(__file__).resolve().parent / "assets" / "brand"` so launching from any working directory works reliably.
- Guard optional icon loading with `if _app_icon_path.exists():` before calling `QApplication.setWindowIcon(QIcon(...))`.
- When rendering the wordmark inside PySide6 widgets, pair `dcm-android-toolkit-logo-horizontal-on-light.svg` with `LIGHT_THEME` and `dcm-android-toolkit-logo-horizontal.svg` with `DARK_THEME`, updating on `apply_theme()`.
- Keep `assets/brand/` synchronized with the shared DCM brand kit from `dcm-website/assets/brand/`.
