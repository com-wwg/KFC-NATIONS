# KFC Partners Platform

This project packages the supplied KFC Partners Investment, Express Delivery & Integrated Admin Platform HTML file without changing its page source.

## Run locally in Termux or desktop Python

```bash
python app.py
```

Then open `http://127.0.0.1:8080` in your browser. Keep the terminal running while testing. Press `Ctrl+C` to stop the server.

If port 8080 is already in use:

```bash
PORT=8000 python app.py
```

Then open `http://127.0.0.1:8000`.

## Project files

- `index.html` — the original uploaded platform file, preserved as supplied.
- `app.py` — lightweight Python local web server; no third-party Python packages required.
- `Procfile` — process declaration for a Python host that supports Procfile deployments.

## Important deployment note

The included Python server only serves the HTML application. The supplied page currently stores application data in the browser's local storage; this package does not add a shared database, secure server-side authentication, or a live mobile-money payment integration. Those backend services must be designed and connected separately before treating deposits, withdrawals, balances, referrals, or admin actions as real cross-device transactions.

The original HTML source is intentionally not rewritten in this packaging step.
