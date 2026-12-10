---
title: "Cancelling one agent token: revocation in agent-keybroker 0.2.4"
date: 2026-12-11 09:00:00 +0100
tags: [ai, agents, api-keys, incident-response, open-source]
categories: [Threats and Attacks]
author: [david_cardoner, secai_team]
pin: false
---

In the [first article on agent-keybroker](/posts/agent-keybroker/) the list of limits said you can't cancel a single token, only all of them at once by replacing the signing key. You notice that gap during an incident. The audit log tells you one token is misbehaving, and the only fix also logs out every other agent you have running.

Version 0.2.4 adds `keybroker revoke`. Below is a run on my Mac, then how it works and what it doesn't cover.

## Finding the token

Every line in the broker's audit log carries the token's id, the `jti`. The first article suggested counting refusals per token:

```bash
jq -r 'select(.status >= 400) | [.jti // "none", .status, .denied] | @tsv' audit.jsonl | sort | uniq -c
```

Redirects don't show up there, so look for them separately. An API that never redirects shouldn't produce any:

```bash
jq -r 'select(.status >= 300 and .status < 400) | [.jti, .path] | @tsv' audit.jsonl
```

A token that collects refusals of different kinds in a short time, or a 302 it shouldn't get, is the one to cancel. You need its `jti`, not the token itself.

## The run

On 10/12/2026 I reinstalled the broker from the v0.2.4 tag on my MacBook, issued a 10-minute token through Touch ID, used it once, revoked it and used it again:

```bash
KB=/opt/keybroker/bin/keybroker
U="http://127.0.0.1:8787/anthropic/v1/models"
T=$(sudo -k -u _keybroker env KEYBROKER_SIGNING_KEY_FILE=/opt/keybroker/etc/signing-key $KB issue anthropic --ttl 10m --config /opt/keybroker/etc/grants.toml)
curl -s -o /dev/null -w "HTTP %{http_code}\n" -H "Authorization: Bearer $T" -H "anthropic-version: 2023-06-01" "$U"
sudo -k -u _keybroker $KB revoke "$T"
curl -s -w "  HTTP %{http_code}\n" -H "Authorization: Bearer $T" -H "anthropic-version: 2023-06-01" "$U"
tail -2 /opt/keybroker/var/audit.jsonl
```

```text
HTTP 200
revoked 2af8c4f348ddf8be (added to /opt/keybroker/var/revoked)
{"error": "token revoked"}  HTTP 401
{"ts": 1796907512.302, "method": "GET", "path": "/anthropic/v1/models", "grant": "anthropic", "jti": "2af8c4f348ddf8be", "status": 200, "bytes": 15226, "ms": 346}
{"ts": 1796907513.599, "method": "GET", "path": "/anthropic/v1/models", "grant": "anthropic", "jti": "2af8c4f348ddf8be", "status": 401, "denied": "token revoked", "ms": 5}
```

The first call went through to Anthropic's models endpoint. The second was refused by the broker without reaching Anthropic. The 1.3 seconds between them is mostly me approving Touch ID. The broker wasn't restarted, so the log shows the last request that worked and the first that didn't, with the same `jti`.

![Terminal run of keybroker revoke, HTTP 200 then token revoked with HTTP 401 and the two audit log lines](/assets/img/posts/keybroker-revoke/revoke-run.png)

In the test I passed the whole token to `revoke`, because I had it in a variable. For a real incident, pass the `jti` from the audit log instead. Whatever you give `sudo` ends up in its log and in `ps`, and the token is the thing you're trying to keep contained.

My first attempt got a 400 instead of the 200. zsh had put a backslash in front of a `;` in the pasted command, the `;` ended up in the URL, and the broker refused `/anthropic/v1/models;` as a suspicious path. That check runs after the token check but before anything is sent upstream, so nothing reached Anthropic. I revoked that token too, and its next request got the 401.

## How it works

`revoke` takes a `jti` or a whole `kb1.` token and appends one line to a file: the id and the time. It doesn't need the signing key, since the id can be read from the token without checking its signature.

On each request, once the token's signature and expiry check out, the broker looks at that file's inode, size and modification time, and reads it again if any of them changed. So a revocation applies from the next request without a restart. Because it's a file, it also survives one. If the file doesn't exist, nothing is revoked.

The file is `/opt/keybroker/var/revoked` on macOS, in a folder owned by the service user `_keybroker`. You write to it through the same `sudo -u _keybroker` step that issues tokens. An agent running as you can't write there, so it can't take a token off the list.

On Linux, systemd hands the service copies of its grants, signing key and API key from `/etc/keybroker` when it starts, and never refreshes them. A revocation list passed the same way would only be read at the next restart. So on Linux the list lives in `/var/lib/keybroker/revoked`, in a directory systemd creates with `StateDirectory=`. I haven't run revocation on Linux or Windows yet, and the README says so.

## Why an agent can't revoke its own token

I considered an endpoint an agent could call to cancel its own token when it finishes. Cancelling only takes access away, so a hijacked agent couldn't gain anything from it. It could cancel other agents' tokens, though. Their ids are in the audit log, which any local user can read, and on macOS a process running as you can read another agent's environment, token included, with `ps -E`. That's a nuisance rather than a leak, but nothing needs the endpoint today, so I left it out.

## What it doesn't do

- A request that is already in flight finishes, streaming or not. The token stops working from its next request.
- Requests made before the revoke stand. Check what the token did in the audit log.
- It doesn't stop the agent. A hijacked agent is still running, and it can ask for another Touch ID prompt. Kill the process too.
- You'll be approving a sudo prompt at the moment an agent might be hijacked. Approve it only right after you typed `revoke` yourself. A prompt you didn't start gives away the key, not just a token.
- It doesn't help if the signing key leaked. Whoever has it can mint new tokens with new ids. Replacing the key is still the fix for that.
- The broker can't see where the agent went after a redirect. In the first article's demo, the agent followed a redirect to an attacker's server and took the token with it. That token only works through your own broker, but it's the one to revoke. To confirm where the agent went, you need logs from outside the broker, such as a firewall or proxy that records outgoing connections. Match the time of the 302 in the audit log with a connection from the agent's process to a host you don't recognise.
- The list is never pruned. Each line is about 28 bytes and needs a sudo approval, so I haven't needed to. Deleting the file lifts every revocation, which only `_keybroker` or root can do.

## Updating

If you installed an earlier version, run the install script again from the v0.2.4 tag:

```bash
D=$(sudo mktemp -d)
sudo git clone -q --depth 1 --branch v0.2.4 https://github.com/cardoner1993/agent-keybroker "$D"
sudo bash "$D/deploy/macos/install.sh"
```

It keeps the keys and adds `--revoked` to the launchd service. It also restarts the broker, which resets request budgets. On a fresh install it asks for your API key, so run it in a terminal you can type into.

The tests added in 0.2.4 check that a revoked token is refused on its next request while a second token keeps working, that the list is still loaded when a new broker starts, and that `serve` and `revoke` use the same file by default.

Sources: [agent-keybroker v0.2.4 README and CHANGELOG](https://github.com/cardoner1993/agent-keybroker), [systemd.exec: StateDirectory and LoadCredential](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html).
