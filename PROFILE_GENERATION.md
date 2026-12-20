# How this profile is generated

Much of this README is built automatically:

- `assets/banner.json` → `scripts/generate_banner.py` → terminal banner
- `assets/skills.json` + `assets/langmix.json` → `scripts/generate_radar.py` → radar charts
- `.github/workflows/stats.yml` and `streak.yml` refresh the stats SVGs every 12 hours

To regenerate locally:

```bash
pip install -r requirements.txt
python scripts/generate_banner.py
python scripts/generate_radar.py
```
