# Using asnban with fail2ban

`asnban` can turn an offending IP into firewall rules for every prefix announced
by the AS that owns it. That is much broader than a normal single-IP ban, so use
it deliberately.

> **Warning:** Banning a whole AS can block unrelated customers, especially for
> cloud and hosting providers. Run `asnban --ban <ip>` first and review the
> prefixes before enabling this as an automatic fail2ban action.

## Install

Install `asnban` so the fail2ban service can execute it. fail2ban runs actions as
root and does not inherit your login shell's `PATH`, so the examples below use an
absolute path. Adjust `/root/.local/bin/asnban` to your actual path
(`sudo command -v asnban`).

```sh
sudo uv tool install --python 3.15 git+https://github.com/SharkyRawr/asnban
```

Warm the bgp.tools cache so the first ban does not wait for the ~32 MB table
download:

```sh
sudo /root/.local/bin/asnban --asn 13335 >/dev/null
```

## Test the lookup

These commands only print results; they do not change the firewall.

```sh
sudo /root/.local/bin/asnban --ip 203.0.113.10
sudo /root/.local/bin/asnban --ban 203.0.113.10
```

The second command shows every prefix that would be blocked.

## fail2ban action

Create `/etc/fail2ban/action.d/asnban.conf`:

```ini
[Definition]
actionstart =
actionstop =
actioncheck =
actionban = /root/.local/bin/asnban --ban <ip> --iptables-insert | /bin/sh
actionunban = /root/.local/bin/asnban --ban <ip> --iptables | sed 's/ -A / -D /' | /bin/sh
```

- `--iptables-insert` generates `iptables -I INPUT` / `ip6tables -I INPUT` rules.
- The generated commands are piped to `/bin/sh` for execution.
- `actionunban` rewrites `-A` to `-D` so expired bans remove their rules.

## Enable it in a jail

Add the action to a jail in `/etc/fail2ban/jail.d/sshd.local`:

```ini
[sshd]
enabled = true
action = asnban
```

Then reload and check the configuration:

```sh
sudo fail2ban-client -t
sudo fail2ban-client reload
```

## Test the action

Only do this with an IP you control: it bans that IP's entire AS.

```sh
sudo fail2ban-client set sshd banip 203.0.113.10
sudo iptables -S INPUT
sudo ip6tables -S INPUT
sudo fail2ban-client set sshd unbanip 203.0.113.10
```

## Caveats

- A single ban adds one rule per prefix; large ASNs can add hundreds or
  thousands of rules.
- `actionunban` is best effort. It removes the first matching rule, so shared
  or duplicate bans can interfere with each other.
- `actionstop` is empty, so rules survive a fail2ban restart or stop. Remove them
  with `iptables -D INPUT -s <prefix> -j DROP` if needed.
- The bgp.tools table is cached for two hours, so prefix data can lag by roughly
  30 minutes.
- For very large ASNs, consider an ipset-backed fail2ban action instead of one
  iptables rule per prefix.
