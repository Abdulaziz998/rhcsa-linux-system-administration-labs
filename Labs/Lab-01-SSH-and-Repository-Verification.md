# Lab 01 — SSH and repository verification

**Status:** In progress

## Objective
Deploy a second RHEL 10.3 minimal VM and administer both systems remotely from macOS.

## Environment

| VM | Last observed IPv4 (DHCP) | SSH |
|---|---|---|
| Server1 | 192.168.64.2 | Verified |
| Server2 | 192.168.64.3 | Verified |

Server2 was installed using UTM, ARM64 DVD ISO, 3 GiB RAM and a 20 GiB virtual disk. After installation, the ISO was ejected; a stalled reboot was resolved by restarting the VM.

## Remote administration
From macOS, connect using `ssh <local-user>@<server-ip>`. Both password-authenticated sessions succeeded. Host key prompts were accepted during initial connections; independent fingerprint verification was not documented.

## Hostname configuration (Server1)
```bash
sudo hostnamectl set-hostname server1
hostname
```
Observed output: `server1`. Reconnecting refreshed the shell prompt.

## Subscription and repository verification (Server1)
```bash
sudo subscription-manager identity
sudo dnf repolist
```
Registration identity was returned successfully. Account and system identifiers are intentionally omitted.

Observed repository IDs:
```text
rhel-10-for-aarch64-appstream-rpms
rhel-10-for-aarch64-baseos-rpms
```
BaseOS provides core OS packages; AppStream provides additional software. Repository listing confirms enabled repositories, not a completed package download test.

## Remaining checks
- Verify Server2 registration and repositories.
- Test server-to-server connectivity.
- Verify package metadata access and establish clean recovery checkpoints.

## Evidence
Sanitized command results are recorded above; original screenshots are not yet uploaded. No credentials are included.
