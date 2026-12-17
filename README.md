# srv-caprover

Make commands to start [CapRover](https://caprover.com) on a remote Ubuntu server.

- For anyone who wants to set up CapRover (a self-hosted app platform) on their own server.
- Wraps the `docker run` command for the `caprover/caprover` image in a Makefile.

Status: old (2019), not maintained. Install steps are out of date. The official CapRover docs are the better starting point today.

Before you start:
- The server needs a static public IP.
- Allow inbound traffic on ports 80 and 443 from all IPs.

## Quick start

1. Prepare the server: Docker, Make and npm. See [docs/server-setup.md](docs/server-setup.md).
2. Clone the repo:
   ```
   git clone https://github.com/alialfredji/srv-caprover.git
   cd srv-caprover
   ```
3. Create `.env.local` with your settings. Use `.env` as the example.
4. Start CapRover:
   ```
   make run
   ```

## Usage

- `make run`: start the CapRover container.
- `make stop`: leave the Docker swarm, which stops CapRover.

Troubleshooting:
- Set `BY_PASS_PROXY_CHECK='TRUE'` to skip the proxy check.
- Pass the server's public IP with `MAIN_NODE_IP_ADDRESS='remote-server-public-ip'`.

### Connect a domain

In your DNS console, add:

- TYPE: A record
- HOST: `*.something`
- POINTS TO: the IP address of your server
- TTL: doesn't matter

### Finish the server setup

```
sudo npm install -g caprover
caprover serversetup
```

In question 2 of `caprover serversetup`, enter the internal IP of the server.

## Docs

- [docs/server-setup.md](docs/server-setup.md): install Docker and the other tools on Ubuntu.
