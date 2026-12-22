# Run OrraBot on your own server

Self-hosting OrraBot for yourself is free and needs no licence. A team or company needs a business licence only to
run the business features in production (Installations and hosted sign-in, budgets, your own prices, your brand and
seats). The licence's price is not set yet: to use those features now, write to
[contact@qubators.org](mailto:contact@qubators.org).

Every route below runs the published server image, `ghcr.io/emmacyril/orrabot-server`, at the version of the newest release.

## One command, on your own domain (recommended)

You need Ubuntu 22.04 or 24.04 on x86-64, 2 cores, 4 GB of memory and 20 GB of free disk. You also need a domain
name, such as `orra.example.com`, whose A record points at the server, and ports 80 and 443 open.

```sh
curl -fsSL https://raw.githubusercontent.com/emmacyril/orrabot-releases/main/deploy/install.sh | sudo sh -s -- --domain orra.example.com
```

The installer checks the server before it changes anything and says how to fix what it finds. Then it installs
the server, HTTPS (from Let's Encrypt) and the bots' sandbox in `/opt/orrabot`, and says how the first admin signs
in.

- `--check`: only check the server; nothing is changed.
- `--install-docker`: install Docker first, when the server has none.
- Run the same command again to update or repair; your settings and data are kept.
- `--uninstall`: stop the server and keep its data.

To update later: `sudo /opt/orrabot/update.sh`. It keeps a copy of your data and goes back to the version you had if
the new one does not start.

## By hand, with Docker Compose

```sh
git clone https://github.com/emmacyril/orrabot-releases orrabot && cd orrabot/deploy
cp .env.example .env                          # set DOMAIN (and ENGINES)
docker compose pull omb && docker compose up -d
docker compose exec omb orrabot pair      # gives a link: https://<DOMAIN>/pair#code=…
```

Caddy gets the certificate. To update: `git pull && ./update.sh`.

## Podman (rootless, as a service)

> **This install isolates less than the Docker one.** The server shares the machine's network, so a port a bot opens
> is open on every interface, and bots can reach every loopback service on the machine. Use it on a machine only you
> sign in to, behind a host firewall (`ufw`, `firewalld`) that lets in only what you mean to serve.

It needs Linux and Podman 4.9 or newer. Run it as your own user, without `sudo`:

```sh
curl -fsSL https://raw.githubusercontent.com/emmacyril/orrabot-releases/main/deploy/podman/install.sh | sh
podman exec -it orrabot orrabot pair      # a code, and a sign-in link for this machine's browser
```

It installs the server as your user's systemd service, which systemd restarts when it fails. To start it at boot
without you signing in, an administrator runs `sudo loginctl enable-linger "$USER"`; the installer prints that line
and never runs `sudo` itself. The server answers only on `127.0.0.1:8799` unless you add `--lan` (other devices on
this network, over plain http).

To update: `~/.local/share/orrabot/update.sh`, or run the install command again.

## Connect the OrraBot app

Paste the link that `orrabot pair` gives into OrraBot: **＋ → Connect to another computer**. You can also type the
server's address (`orra.example.com`) and the pairing code in their own fields.
