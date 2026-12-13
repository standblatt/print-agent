# Standblatt print agent

The print agent is a small program on a computer next to the printers of a shooting range. It only makes outgoing
HTTPS requests to [Standblatt](https://github.com/standblatt/server): it reports the local printers and their
options, waits for print jobs (long polling) and prints them. No port needs to be opened at the range.

## Desktop app

*Standblatt Print Agent* for the computer next to the printers, from the
[latest release](https://github.com/standblatt/print-agent/releases/latest):

- Windows: `Standblatt-Print-Agent-Setup.exe` installs the app for the current user without admin rights, with a
  start menu and desktop shortcut, and starts it with Windows. It is not signed yet: Windows SmartScreen asks once,
  *More info → Run anyway*. `standblatt-print-agent-app-windows-amd64.exe` is the same app without installer.
- macOS: `standblatt-print-agent-app-darwin-arm64.dmg` (Apple silicon) or `-amd64.dmg` (Intel); drag the app into
  *Applications*. It is not signed yet: open it the first time with *right click → Open*.
- Linux: `standblatt-print-agent-app_<version>_<arch>.deb` or the `.rpm`.

Start it, click *Connect a range* and confirm the code it shows in Standblatt. On Windows and macOS the app tells
when a new version is out and installs it with *Update now*; on Linux the package manager updates it. `SHA256SUMS` in the release lists the
checksums of all files.

## Headless agent for Linux (CUPS)

1. In Standblatt, **Ranges → Set up the printers → Add print agent**; copy the token (shown only once).
2. Download `standblatt-print-agent-linux-amd64` or `-arm64` from the
   [latest release](https://github.com/standblatt/print-agent/releases/latest) and install it as a systemd service:

    ```sh
    install standblatt-print-agent-linux-amd64 /usr/local/bin/standblatt-print-agent
    printf 'STANDBLATT_URL=https://app.standblatt.ch\nSTANDBLATT_AGENT_TOKEN=<token>\n' > /etc/standblatt-print-agent.env
    chmod 600 /etc/standblatt-print-agent.env
    cat > /etc/systemd/system/standblatt-print-agent.service <<'EOF'
    [Unit]
    Description=Standblatt print agent
    After=network-online.target cups.service
    Wants=network-online.target

    [Service]
    EnvironmentFile=/etc/standblatt-print-agent.env
    ExecStart=/usr/local/bin/standblatt-print-agent
    Restart=always
    RestartSec=5
    DynamicUser=yes

    [Install]
    WantedBy=multi-user.target
    EOF
    systemctl enable --now standblatt-print-agent
    ```

3. Back in Standblatt, the agent shows as *online* with its printers. Assign a printer and its options to each
   document.

`journalctl -u standblatt-print-agent` shows the log.

### Update the Linux Setup

Change the architecture if needed.

```sh
sudo systemctl stop standblatt-print-agent.service
sudo wget -O /usr/local/bin/standblatt-print-agent https://github.com/standblatt/print-agent/releases/latest/download/standblatt-print-agent-linux-amd64
sudo chmod +x /usr/local/bin/standblatt-print-agent
sudo systemctl restart standblatt-print-agent.service
```

## Configuration

| Variable | Description |
|---|---|
| `STANDBLATT_URL` | base URL of Standblatt, e.g. `https://app.standblatt.ch` |
| `STANDBLATT_AGENT_TOKEN` | token from *Add print agent*; several tokens separated by commas serve several ranges from one computer |

## Behaviour

- Printers and their options come from `lpstat -e` and `lpoptions -p <printer> -l`; documents are printed with
  `lp -d <printer> -t <title> -o <options>`, the options set in the printing setup of the range.
- The agent reports its printers at start and every five minutes. A job that is not confirmed within two minutes goes
  back to the queue; after three attempts it fails.
- Standblatt treats an agent as online when it was seen within the last minute. Revoking the agent in Standblatt
  invalidates its token immediately.

## Development

```sh
make app-headless # bin/: the headless agent for this computer and the Linux release binaries
make app          # bin/: the desktop app for this computer's operating system (needs Node.js)
make app-windows  # bin/: the desktop app for Windows, also cross-compiled from macOS or Linux
make app-installer # bin/: that app with its Windows installer (needs makensis)
make app-mac      # bin/: the desktop app for this Mac as a bundle (signed ad hoc, runs only here)
make app-dmg      # bin/: that bundle as a disk image (GOARCH=amd64 for Intel Macs)
make app-linux    # bin/: the desktop app for Linux; on Linux with the GTK 4 and WebKitGTK 6.0 dev packages
make app-linux-packages # bin/: that app as .deb and .rpm (needs fpm)
make dev          # the desktop app in a window on this computer, rebuilt on changes (wails3 dev)
make prepare      # gofmt, go vet, staticcheck, svelte-check, doc comments; before every commit
make test         # Go tests and the contract test against the server image of the CI (needs Docker)
make clean
```

The desktop app lives in `app/`, its own Go module with [Wails 3](https://v3.wails.io), so the headless agent stays
free of Wails. Its frontend (`app/frontend/`) is Svelte with Tailwind and Lingui; `npm run i18n` there updates the
translations in `src/locales/`.

## License

[AGPL-3.0](LICENSE)
