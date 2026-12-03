# AERIS — Linux VPN Client Case Study

AERIS is a desktop VPN client prototype for connecting to a user-managed server. This portfolio repository documents one tested Linux scenario: installing the client, bringing up a connection from the desktop UI, verifying traffic, and returning to normal networking after disconnect.

## What was built

- A desktop interface for configuring, connecting, disconnecting, and reopening a saved connection.
- A Linux `.deb` package that includes the application runtime.
- A Hysteria2 connection to a Debian test server.
- An acceptance checklist that distinguishes a running connection from verified traffic through the tunnel.

## What was verified

The Hysteria2 package was tested on a clean **Linux Mint 22.1 (amd64)** virtual machine. The results below are recorded in the project's November 2026 test notes; they are not a new test run.

| Scenario | Observed result |
| --- | --- |
| Install the package and open the client | Installed and launched from the packaged runtime |
| Configure and connect from the desktop UI | The test connection started |
| Check the data path | DNS resolved and an HTTPS request returned HTTP 200 through the tunnel interface |
| Disconnect explicitly | Ordinary DNS resolution and HTTPS access worked after disconnect |
| Reopen the client | The saved connection was available without automatically reconnecting |

## Why these checks mattered

A running process or a connected indicator does not prove that traffic passes through the VPN. The test checked the actual data path, then checked normal connectivity after disconnect. Reopening the app was a separate check to catch an unwanted automatic reconnect.

## Scope

This is a prototype case study, not a production release or a security audit. The Linux results above do not establish support for other distributions or Windows, end-to-end Xray support, or a strict kill switch across failure scenarios.

This repository is documentation only. It does not include the working source tree, installer binaries, live server addresses, or connection credentials.
