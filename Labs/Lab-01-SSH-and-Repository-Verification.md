# Lab 01 — SSH and repository verification

**Status:** Core setup and HTTP deployment verified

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


## Server2 repository and network verification
`sudo subscription-manager identity` confirmed registration; `sudo dnf repolist` listed BaseOS and AppStream. `ping -c 4 192.168.64.2` returned 4/4 replies, 0% loss, average 1.427 ms. `sudo dnf makecache` successfully cached metadata.

## Apache installation and service management (Server2)
```bash
dnf search httpd
sudo dnf install httpd -y
systemctl status httpd
sudo systemctl start httpd
systemctl status httpd
sudo systemctl enable httpd
systemctl is-enabled httpd
```
Installed Apache 2.4.63 and dependencies (12 packages). Service changed from inactive to active (running), listening on port 80. Boot enablement returned `enabled`. Startup warnings did not prevent operation; reboot persistence was not tested.

## Firewall configuration (Server2)
```bash
sudo firewall-cmd --state
sudo firewall-cmd --list-all
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```
Firewalld was running; public zone initially allowed cockpit, dhcpv6-client and ssh. Both changes returned success; runtime service list included http.

## Remote HTTP verification
From Server1, `curl -I http://192.168.64.3` returned HTTP 403 with Apache response headers, confirming reachability. On Server2:
```bash
echo "Welcome to Abdulaziz's RHCSA Linux Lab" | sudo tee /var/www/html/index.html
```
From Server1:
```bash
curl http://192.168.64.3
```
Observed response: `Welcome to Abdulaziz's RHCSA Linux Lab`.

## Remaining checks
Server1 metadata download, reboot persistence and recovery checkpoints have not been verified. Evidence consists of sanitized terminal output; no screenshots or account identifiers included.
