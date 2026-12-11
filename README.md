# hearth_watchers

Local system watchmen for the Hearth — five deterministic monitors, a
token-gated web UI, and a small CPU-only model that explains alerts in plain
language. Nothing leaves the machine unless you turn escalation on.

## The five watchmen

- **machine** — load, RAM, swap, disk, GPU utilization/temperature (nvidia-smi when present)
- **doors** — the Hermes door ports (rook, lyra, spark, kaelen, eli, kindle, brandy, duck)
- **network** — SSH failures from the system log, canary files
- **ollama** — is the model server up, which models are resident
- **world** — MVW, the family room, the trainer webapp

Anything that trips a threshold becomes an event (`info` / `warn` / `crit`),
shown in the web UI and appended to `~/.config/hearth-watcher/alerts.log`.
Detection is always deterministic code. Only when events fire, a small local
model (default `qwen2.5:0.5b`, CPU — never touches the GPU) writes a one-line
explanation and suggested action. The model explains; it never watches.

## Run

```sh
python3 -m watcher.webapp          # serve the UI (default 127.0.0.1:8760)
./run.sh                           # same thing
python3 -m watcher --once          # one sweep, human-readable report
python3 -m watcher --once --json   # one sweep, raw JSON for other tools
```

The first run prints an access token (stored in
`~/.config/hearth-watcher/web_token`) and serves at
`http://localhost:8760`. From the phone over Tailscale:

```sh
sudo tailscale serve --bg http://localhost:8760
```

## Configuration

First run writes `~/.config/hearth-watcher/config.json`. Edit it to
add/remove door ports, services, canary files, and thresholds. To make the
SSH watch useful:

```sh
sudo usermod -aG adm $USER   # then log out and back in
```

## Escalation (email + SMS)

Off by default — destinations live only in the local config file, never in
this repo. Edit `~/.config/hearth-watcher/config.json`:

```json
"notify": {
  "enabled": true,
  "smtp_host": "smtp.gmail.com",
  "smtp_port": 587,
  "user": "you@gmail.com",
  "password": "APP PASSWORD, not the account password",
  "to": ["you@gmail.com"],
  "sms": ["your-number@vtext.com"],
  "cooldown_minutes": 15
}
```

Gmail requires an App Password (Google account → Security → 2-Step
Verification → App passwords); the account password will not work over SMTP.
SMS recipients get a compact 160-character message through the carrier
gateway — try `@vtext.com`, then `@txt.att.net`, then `@tmomail.net` and
keep the one that arrives. The same alert text is never re-sent within the
cooldown window. Verify end to end:

```sh
python3 -m watcher --test-notify
```

## Files

- `watcher/core.py` — collectors, thresholds, sweep
- `watcher/judge.py` — the small explaining model (Ollama, CPU)
- `watcher/notify.py` — email + SMS escalation
- `watcher/webapp.py` — token-gated status UI
- `watcher/__main__.py` — CLI (`--once`, `--json`, `--test-notify`)
