# Contributing

Thanks for your interest in airtest-reports.

## Reporting issues

- Describe the device model, Android version, and Airtest version.
- Attach the relevant log lines and, if possible, the screenshot that
  triggered the problem.
- For cloud-device issues, note whether you use local ADB or a cloud pool.

## Pull requests

1. Fork the repository and create a feature branch.
2. Keep changes focused; one topic per pull request.
3. Do not commit real accounts, device serials, internal addresses, or
   screenshots containing personal information. Use placeholders in
   `data/*.json` examples.
4. Make sure `data/*.json` files remain valid JSON (CI checks this).
5. Update the README when you add or change a web endpoint.

## Development setup

```bash
pip install -r requirements.txt
python app.py
```

The web console listens on port 5000 by default. Android devices must be
reachable through ADB; cloud device pools additionally need Edge running
with CDP enabled (see README).
