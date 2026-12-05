---
title: "Voltius: why I stopped SSHCraft and contribute there instead"
description: "Two weeks after its first release I stopped working on my own SSH client SSHCraft. The reason is Voltius. What the client does and what I have contributed to it."
metaTitle: "Voltius instead of SSHCraft: I contribute there now"
metaDescription: "Why I stopped working on my SSH client SSHCraft, what Voltius can do and which features I have contributed to it so far."
date: 2026-12-05
author: "Moritz Kohm"
tags: ["voltius", "sshcraft", "ssh", "rust", "open-source", "self-hosting"]
---

In mid-November I introduced [SSHCraft](/en/news/sshcraft-2026-11) here, my own
SSH client with sync through your own server. Shortly after, I came across
**[Voltius](https://voltius.app)**, and I have not worked on SSHCraft since. I
contribute to Voltius instead.

## Why I stopped SSHCraft

Voltius already had almost everything on my SSHCraft list, and some of what I
had planned for much later. SFTP, the next big step for SSHCraft, is done there.
There is an Android app too. And the database client I wanted to build as a
separate app next to SSHCraft has been part of Voltius since version 0.90.

Several people work on Voltius, and a new version comes out almost every day.
On my own I would not have got there for a long time. It made more sense to
bring the things SSHCraft had and Voltius lacked over to Voltius.

The SSHCraft source stays on [GitHub](https://github.com/Musiker15/sshcraft),
but there will be no new releases.

## What Voltius is

Voltius is an SSH, SFTP and serial client for Windows, Linux, macOS and
Android, built with Rust and Tauri and open source under the AGPL-3.0. The core
features are free and need no account. What I like about it:

- Hosts, keys and snippets live on the device first. Sync is end-to-end
  encrypted, either device to device on the local network or through storage
  you control (Gist, Cloudflare, S3).
- In the terminal: jump hosts, agent forwarding, proxies, split panes with
  broadcast, snippets with variables, and sessions that survive an app restart
  through tmux or screen.
- SFTP, FTP and WebDAV in two panes, host to host as well, with resumable
  transfers.
- Docker, Podman and Proxmox LXC, plus live CPU, memory and disk stats.
- An MCP server that lets Claude Code, Cursor or VS Code drive Voltius. It is
  off by default and only reachable locally.
- Plugins and themes from its own marketplace.

I run the Voltius server part myself on my own server, as a Docker container
with PostgreSQL behind Apache, the same way I ran the SSHCraft sync server
before.

## What I have contributed so far

First I brought over the features SSHCraft had and Voltius did not, each as its
own pull request. All 13 have been merged:

- connecting through a `ProxyCommand`
- one shared connection for all tabs of a host
- Wake-on-LAN to wake up sleeping machines
- port forwarding to a Unix socket on the server
- `ssh://` links and desktop shortcuts for hosts
- Podman where a host has no Docker
- signing in with OpenSSH user certificates
- host certificates from a certificate authority, and `UpdateHostKeys`
- verification codes at sign-in, optionally filled from a TOTP in the vault
- importing SSH keys and credentials from 1Password, Bitwarden and Proton Pass
- the German translation of the interface

After that I moved on to things I ran into in daily use. The new database client
showed databases in containers as offline even when they were running, and
queries on MariaDB hung because Voltius read the schema of every database on the
server instead of just the connected one. I also added two features: Voltius
now finds databases installed directly on the host, and it can connect through
a Unix socket on the jump host.

A user reported that SFTP stalled at about 10 MB/s on a local network. The cause
was that only one request was in flight at a time. My fix keeps several reads
and writes going at once. I also moved all dependencies to their latest
versions, split by area so that each step can be reviewed on its own.

Most recently I worked on the admin dashboard you use to manage your own
Voltius server: a new look matching the web portal, teams, signed-in devices,
running terminal sessions, a filterable audit log, two-factor management and a
few other things. The server endpoints for these are in separate pull requests
against the server.

Those pull requests are still open, more than 30 as of today. You can find all
of my contributions in the
[list of my pull requests](https://github.com/pulls?q=is%3Apr+author%3AMusiker15+org%3AVoltiusApp).

## Try it yourself

Voltius is available for all platforms at [voltius.app](https://voltius.app),
the source is on [GitHub](https://github.com/VoltiusApp/voltius) and the docs
are at [docs.voltius.app](https://docs.voltius.app). On Linux a single command
sets up the package repository:

```bash
curl -fsSL https://repo.voltius.app/setup.sh | sudo bash
```

On first start Voltius reads the hosts from your `~/.ssh/config`. If you let
SSHCraft write your hosts back to that file, moving over takes very little
effort. This post is also available in [German](/de/news/voltius-2026-12).
