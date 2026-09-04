# Running as a systemd service

This is a third option alongside pm2 (`pm2:*` npm scripts) and Docker
(`docker-compose.yml`, `deploy.sh`) for keeping the bot running on a
persistent Linux box (a VPS, home server, etc). Use whichever fits — this
doc covers systemd specifically, since it needs nothing beyond what's
already on a standard Linux install (no extra process manager, no Docker
daemon) and survives reboots out of the box.

## Prerequisites

- Bun installed for the user that will run the bot (`curl -fsSL https://bun.sh/install | bash`)
- The repo cloned/copied to its final location on the server, e.g. `/opt/discord-tezos-previews`
- `.env` filled in at the repo root (`cp .env.example .env`, then edit)
- `bun install && bun run build` already run once, so `dist/index.js` exists

## 1. Create a dedicated service user

Don't run the bot as root or your personal login user. A system account
with no shell and no login capability is enough:

```bash
sudo useradd --system --create-home --shell /usr/sbin/nologin tezosbot
```

`--create-home` gives it a home directory so bun's installer and any
per-user cache/config has somewhere to live.

## 2. Put the code where the service expects it

```bash
sudo mkdir -p /opt/discord-tezos-previews
sudo cp -r . /opt/discord-tezos-previews          # or git clone directly there
sudo chown -R tezosbot:tezosbot /opt/discord-tezos-previews
```

Install bun for that user and build once:

```bash
sudo -u tezosbot bash -lc '
  cd /opt/discord-tezos-previews
  curl -fsSL https://bun.sh/install | bash
  ~/.bun/bin/bun install
  ~/.bun/bin/bun run build
'
```

Note the bun path it prints (usually `/home/tezosbot/.bun/bin/bun`) —
you need the exact path for the unit file's `ExecStart`, since systemd
doesn't read `~/.bashrc`/`PATH` the way an interactive shell does.

## 3. Install the unit file

Copy the example and fill in the placeholders (`User`/`Group`,
`WorkingDirectory`, `ExecStart`'s bun path):

```bash
sudo cp discord-tezos-previews.service.example /etc/systemd/system/discord-tezos-previews.service
sudo nano /etc/systemd/system/discord-tezos-previews.service
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now discord-tezos-previews
```

`enable` makes it start on boot; `--now` also starts it immediately.

## 4. Check it's running

```bash
sudo systemctl status discord-tezos-previews
sudo journalctl -u discord-tezos-previews -f
```

The bot logs to both stdout (captured by `journalctl` above, since the
unit sets `StandardOutput=journal`) and to `logs/combined.log` /
`logs/error.log` inside the repo directory (via winston, same as any
other run mode). Check those files if journald's rotation policy is
too aggressive for your needs.

## Common operations

| Task | Command |
|---|---|
| Restart after a code change | `sudo systemctl restart discord-tezos-previews` |
| Stop | `sudo systemctl stop discord-tezos-previews` |
| Disable autostart | `sudo systemctl disable discord-tezos-previews` |
| Tail logs | `sudo journalctl -u discord-tezos-previews -f` |
| Check status/last exit code | `sudo systemctl status discord-tezos-previews` |

## Deploying an update

```bash
sudo -u tezosbot bash -lc '
  cd /opt/discord-tezos-previews
  git pull
  ~/.bun/bin/bun install
  ~/.bun/bin/bun run build
'
sudo systemctl restart discord-tezos-previews
```

## Why these settings

- **`Restart=on-failure` + `StartLimitBurst=5`/`StartLimitIntervalSec=60`**:
  auto-recovers from a crash (e.g. a transient Discord API failure) but
  stops retrying if it's crash-looping (e.g. a bad token), instead of
  hammering Discord's API or spinning forever.
- **Dedicated non-root user + `NoNewPrivileges`/`PrivateTmp`**: the bot
  only needs outbound network access and its own directory — it has no
  reason to run as root or touch other users' files.
- **`EnvironmentFile=-/opt/.../.env`**: the leading `-` means systemd
  won't fail to start if the file is briefly missing (e.g. mid-deploy);
  the app's own dotenv loading is still what actually reads the secrets.
