# Getting started

## Download and preview

1. Open the [repository](https://github.com/treveansalt/project-bee-link), choose **Code → Download ZIP**, and extract it.
2. Open the `app` folder.
3. Double-click `OPEN-BEE-LINK.html` in a normal browser for the self-contained simulated preview.

The preview is for exploration and replay. Use the dashboard served by the receiver when connecting to a running logger. Demo values are synthetic, not decoded Ultra Bee readings.

## Run the receiver on this computer

Install Python 3.11 or later. On Windows, `START-BEE-LINK.cmd` starts the receiver and opens the dashboard. Alternatively, open a terminal inside `app` and run:

```sh
python server.py
```

On macOS or Linux, use `python3 server.py` if that is your Python command. Open **http://127.0.0.1:8765** and keep the terminal running. Ctrl+C stops the receiver.

The main receiver needs only the Python standard library. The optional MQTT bridge has separate dependencies. With no gateway connected, live mode correctly shows missing data.

## Open the dashboard on your phone

Use a random token of at least 24 characters and bind the receiver to the LAN. Inside the `app` directory:

Windows PowerShell:

```powershell
$env:BEELINK_TOKEN = '<your-random-secret>'
python server.py --host 0.0.0.0
```

macOS or Linux:

```sh
export BEELINK_TOKEN='<your-random-secret>'
python3 server.py --host 0.0.0.0
```

Generate a suitable token locally with `python -c "import secrets; print(secrets.token_urlsafe(32))"`. Use the generated value rather than the placeholder.

On a phone connected to the intended local network, open `http://<logger-ip>:8765`. In **Connection & setup**, enter the receiver address and token, then choose **Connect**. The token stays in tab memory, not the URL or browser storage.

Restrict firewall access to the intended LAN. Plain HTTP does not encrypt local traffic. Use a trusted HTTPS reverse proxy on shared or untrusted networks; do not forward the receiver directly to the internet.

## Docker alternative

With Docker installed and `BEELINK_TOKEN` set, run from `app`:

```sh
docker compose up --build -d
```

The Compose configuration retains SQLite in the `beelink-data` named volume. Container deployment has not been validated in the project test record; test it before relying on unattended logging.

Continue with [Using the dashboard](https://github.com/treveansalt/project-bee-link/wiki/Using-the-Dashboard) and [Logging and backups](https://github.com/treveansalt/project-bee-link/wiki/Logging-and-Backups).