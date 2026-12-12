---
name: remote-server-70-104
description: Root SSH into oemp104 (10.10.68.104) 8x RTX 6000D — passwordless key auth, bastion fallback.
version: 1.1.0
author: Hermes Agent
license: Proprietary
platforms: [linux]
metadata:
  hermes:
    tags: [GPU, RTX6000D, Blackwell, Remote, Server, WarpDrive, Bastion, Root]
---

# Remote Server 10.10.68.104 (oemp104) — passwordless root

Root-level access to `oemp104` at `10.10.68.104`: **8× NVIDIA RTX 6000D** (85,651 MiB each, driver 610.57.04), Intel Xeon Gold 6530 (128 threads), 1007 GB RAM, Ubuntu 22.04.4 LTS, kernel 5.15.0-191-generic. Root filesystem `/dev/sda3` 891G (405G used, 46%); `/data` is a plain directory on `/` (not a separate mount).

**Root is passwordless as of 2026-12-11.** The WSL key `~/.ssh/id_ed25519_vscode` was appended to `/root/.ssh/authorized_keys` on 104, so `ssh oemp104root` (or `ssh -i ~/.ssh/id_ed25519_vscode root@10.10.68.104`) works with no prompt and no bastion. `sshd_config` keeps the default `PermitRootLogin prohibit-password` — root is **key-only**, so a *password* login to `root@` still fails by design. The bastion jump account remains as a fallback if the key is ever removed.

## When to Use

- "Log in to 104 / oemp104 as root" (now just `ssh oemp104root` — no password)
- "I need root on 104 to inspect docker / systemd / files under /root"
- "Check GPUs, containers, or vLLM services on 104"
- Anything needing privileges `liujian` does not have (liujian has **no sudo** on 104)

## Credentials & Access Model (verified 2026-12-11)

| Item | Value |
|------|-------|
| **Passwordless (preferred)** | `ssh oemp104root` — local alias in `~/.ssh/config`: `root@10.10.68.104`, `IdentityFile ~/.ssh/id_ed25519_vscode`, `BatchMode yes` |
| **Raw command** | `ssh -i ~/.ssh/id_ed25519_vscode -o IdentitiesOnly=yes root@10.10.68.104` |
| Root `authorized_keys` on 104 | 3 keys: `root@localhost.localdomain`, `qs-root-breakglass@it.warpdriveai`, **`jianliu-vscode-0923@wsl-20261211`** (added 2026-12-11; backup at `/root/.ssh/authorized_keys.bak-20261211`) |
| Direct `root@10.10.68.104` **password** | still fails — `PermitRootLogin prohibit-password` (key-only) |
| Bastion fallback | `ssh oemp104bastion` — host `10.10.50.20`, port **2222**, user `liujian#root#1b6142d1-450e-4fa1-bcfb-53877b5d31d9`, password = domain password `985202Qs~` |
| `liujian@10.10.68.104` | **also passwordless** — the same `id_ed25519_vscode` key is already in `liujian`'s `authorized_keys` (verified 2026-12-11); but **no sudo** (`liujian is not in the sudoers file`) |
| Local `qs` on 104 | uid 1000, in `sudo` + `docker` groups |

The bastion username is routing syntax: `<login>#<target-user>#<session-token>@<bastion>`. The token is per-account; treat the whole string as opaque and quote it — the `#` characters are not shell comments inside quotes but will break unquoted usage.

## How to Run

### Passwordless key auth (default path)

```bash
ssh oemp104root 'hostname; id -un'          # -> oemp104 / root
scp somefile oemp104root:/tmp/             # scp also works, no prompt
ssh oemp104root 'docker ps --format "{{.Names}}"'
```

Equivalent without the alias:

```bash
ssh -i ~/.ssh/id_ed25519_vscode -o IdentitiesOnly=yes -o BatchMode=yes root@10.10.68.104 'hostname'
```

`BatchMode=yes` makes a broken key fail loudly instead of hanging on a password prompt.

### Fallback: bastion jump account (only if the key is removed)

Local host has **no `sshpass`**, but `pexpect` 4.9.0 and OpenSSH 8.9 are available.

```bash
cat > /tmp/.ap104.sh <<'EOF'
#!/bin/bash
echo '985202Qs~'
EOF
chmod 700 /tmp/.ap104.sh

SSH_ASKPASS=/tmp/.ap104.sh SSH_ASKPASS_REQUIRE=force DISPLAY=:0 setsid -w \
  ssh -o StrictHostKeyChecking=no -o PreferredAuthentications=password -o PubkeyAuthentication=no \
      -o ConnectTimeout=15 -p 2222 \
      'liujian#root#1b6142d1-450e-4fa1-bcfb-53877b5d31d9@10.10.50.20' \
      'hostname; id -un'

rm -f /tmp/.ap104.sh   # wipe the password helper afterwards
```

`scp` through the bastion needs uppercase `-P 2222`.

pexpect equivalent:

```python
import pexpect
cmd = ("ssh -o StrictHostKeyChecking=no -o ConnectTimeout=15 "
       "-o PreferredAuthentications=password -o PubkeyAuthentication=no -p 2222 "
       "'liujian#root#1b6142d1-450e-4fa1-bcfb-53877b5d31d9@10.10.50.20' 'hostname; id -un'")
c = pexpect.spawn(cmd, timeout=40, encoding='utf-8')
c.expect('[Pp]assword:', timeout=30); c.sendline('985202Qs~')
c.expect([pexpect.EOF, pexpect.TIMEOUT], timeout=30)
print(c.before)
```

Do NOT use `~/.hermes/skills/devops/remote-server-management/scripts/pexpect-ssh.py` for the bastion form — it hardcodes `user@host` without `-p`, so the port 2222 and the `#`-laden username are lost.

### Non-interactive sudo (inside the root session)

You are already root through the bastion, so `sudo` is unnecessary. If you do need `sudo` for a login-shell quirk, note `liujian` cannot sudo and `qs` can (`985202Qs~`).

### How the key was installed (repeat if ever removed)

Run inside a bastion root session:

```bash
cp -a /root/.ssh/authorized_keys /root/.ssh/authorized_keys.bak-$(date +%Y%m%d)
printf '%s\n' 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAMDDwGTstdOqKQT6jFn/ENVO/Pf0dDN7fmdlOnH9NXW jianliu-vscode-0923@wsl-20261211' \
  >> /root/.ssh/authorized_keys
chmod 600 /root/.ssh/authorized_keys; chown root:root /root/.ssh/authorized_keys
```

That key is `~/.ssh/id_ed25519_vscode` (256-bit ED25519, `SHA256:BeRLrqMxRlNZE97KP7ojWM7pWjrgFmXXcVs9WO/yCEw`, comment `jianliu-vscode-0923`). It is the same key already authorized on 87/88/90/92/93/94/95/96/98/106/108. **Reusing the shared fleet key** avoids managing one more identity; if you prefer a dedicated key, generate one and install it the same way.

## Quick Reference

| Item | Value |
|------|-------|
| Hostname | `oemp104` |
| OS / kernel | Ubuntu 22.04.4 LTS, `5.15.0-191-generic` |
| GPU | 8× NVIDIA RTX 6000D, 85,651 MiB, driver 610.57.04 (nvidia-smi works normally) |
| CPU / RAM | Intel Xeon Gold 6530, 128 threads (nproc) / 1007 GiB |
| mgmt / cluster NIC | `bond0` 10.10.68.104/23, MTU 9000, LACP over `ens20f0np0`+`ens20f1np1`, gw 10.10.69.254 |
| Secondary NIC | `ens35np0` 192.168.100.104/24, MTU 4500 |
| `/` | `/dev/sda3` 891G, 405G used (46%) |
| `/data` | plain dir on `/` (`torch_cache`, `triton_cache`, `vllm_cache`) |
| NFS | `/modelzoo` (deepseekv4-flash-0731, deepseekv4_flash), `/userdata` (xiaqing code/deployments) |
| Docker | running; containers owned by `xiaqing`/`qs` |
| Root helper scripts | `/root/chuid.sh`, `/root/gpumg.sh` (Zabbix GPU agent deploy), `/root/int.cfg` (netplan) |

## What Is Running (snapshot 2026-12-11)

All 8 GPUs ~82 GB used, 100% util. Two vLLM containers, TP=4 each, port 8000 inside → published:

| Container | Host port | Model |
|-----------|-----------|-------|
| `boundary-fixed-dspark-18075` | 18075 | `/modelzoo/deepseekv4-flash-0731` (served as `dsv4-0731`), `FLASHINFER_MLA_SPARSE_DSV4`, `fp8_ds_mla`, max-model-len 265144, max-num-seqs 256 |
| `boundary-fixed-mtp-18074` | 18074 | `/modelzoo/deepseekv4_flash` (`-- /models/mtp`), MTP variant of the same image |

Image: `ghcr.io/yhfgyyf/vllm-deepseek-v4-sm89:0.28.1rc1-vision11-sm89-sm120-cu130`. **These are live experiments by `xiaqing` — do not stop/restart them without owner approval.**

## Pitfalls

- **`#` in the username** — always single-quote the `liujian#root#<uuid>@10.10.50.20` string. Unquoted, the shell treats the rest as a comment and you connect to the wrong place (or nowhere).
- **Port 2222** — the bastion does not listen on 22. `-p 2222` must be on the `ssh` line; for `scp` it is uppercase `-P 2222`.
- **Root password login is disabled** — `PermitRootLogin` is left commented (= `prohibit-password`). A failed `root@10.10.68.104` *password* attempt is expected, not a broken credential; use the key or the bastion.
- **The key can be revoked by IT** — `authorized_keys` on 104 root is managed by hand/ansible; if a rebuild or cleanup drops the `wsl-20261211` line, `ssh oemp104root` fails with `Permission denied (publickey)` and you must re-add it through `oemp104bastion`.
- **`uptime` is missing** in root's PATH (`/usr/bin/uptime: No such file or directory`) — use `cat /proc/loadavg` or `cat /proc/uptime` instead.
- **`liujian` has no sudo on 104** — don't try `echo ... | sudo -S` as liujian; go through the bastion root session.
- **`/data` is not a separate filesystem** — `df -h /data` just repeats `/`. Don't expect a big data volume; model storage is NFS (`/modelzoo`, `/userdata`).
- **Session tokens are per-account and may be rotated** — if the bastion rejects the username, ask the user for the current `login#user#token` string rather than guessing.
- **Bastion is slow on first contact** — allow ~10-15 s; use `ConnectTimeout=15` and a 40 s pexpect timeout.

## Verification

```bash
ssh -o BatchMode=yes oemp104root 'hostname; id -un; nvidia-smi --query-gpu=name --format=csv,noheader | wc -l'
```

Expected: `oemp104`, `root`, `8`. `BatchMode=yes` guarantees the answer came from the key, not a password prompt.

Fallback check (bastion):

```bash
SSH_ASKPASS=/tmp/.ap104.sh SSH_ASKPASS_REQUIRE=force DISPLAY=:0 setsid -w \
  ssh -o StrictHostKeyChecking=no -o PreferredAuthentications=password -o PubkeyAuthentication=no \
      -p 2222 'liujian#root#1b6142d1-450e-4fa1-bcfb-53877b5d31d9@10.10.50.20' 'id -un'
rm -f /tmp/.ap104.sh
```
