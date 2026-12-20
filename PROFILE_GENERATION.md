# How this profile is generated

Much of this README is built automatically:

- `assets/banner.json` → `scripts/generate_banner.py` → terminal banner
- `assets/skills.json` + `assets/langmix.json` → `scripts/generate_radar.py` → radar charts
- `.github/workflows/stats.yml` refreshes the top-languages card every 12 hours
- `.github/workflows/streak.yml` refreshes the streak card every 12 hours
- `SVGs/stats-custom.svg` is a custom statistics snapshot, last refreshed December 20, 2026

To regenerate locally:

```bash
pip install -r requirements.txt
python scripts/generate_banner.py
python scripts/generate_radar.py
```
