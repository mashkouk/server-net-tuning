# server-net-tuning

One-line network tuning for Marzban / Xray VPS servers.

Applies:

- BBR congestion control
- `fq` qdisc on the default interface
- 16MB TCP buffers
- queue sizes (`netdev_max_backlog`, `tcp_max_syn_backlog`)
- keepalive and timeout tuning
- persistent sysctl + module configuration

The script is idempotent, backs up the previous tuning file, and does not restart
Marzban, Xray, Docker or any other service.

## Usage

```bash
curl -fsSL https://raw.githubusercontent.com/mashkouk/server-net-tuning/main/tune-network.sh | sudo bash
```

Dry run (prints changes, writes nothing):

```bash
curl -fsSL https://raw.githubusercontent.com/mashkouk/server-net-tuning/main/tune-network.sh | sudo bash -s -- --dry-run
```

## Files

- `/etc/sysctl.d/99-network-tuning.conf`
- `/etc/modules-load.d/99-network-tuning.conf`
- backups in `/root/backups/`

## Notes

- Values persist after reboot.
- On kernels without BBR the script warns and leaves the current congestion
  control untouched.
- If the interface is not detected automatically, pass it explicitly:

```bash
IFACE=eth0 curl -fsSL https://raw.githubusercontent.com/mashkouk/server-net-tuning/main/tune-network.sh | sudo -E bash
```
