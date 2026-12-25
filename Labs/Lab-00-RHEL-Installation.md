# Lab 00 — RHEL installation

## Objective
Deploy a minimal RHEL 10.3 ARM64 server using UTM on Apple Silicon.

## Procedure
1. Download the ARM64 DVD ISO and install UTM.
2. Create a virtualized Linux VM with 3 GiB RAM and 40 GiB virtual disk.
3. Boot the ISO and select Minimal Install and automatic partitioning.
4. Configure a local administrative user, networking and Red Hat registration.
5. Complete installation, eject the ISO and restart.

## Troubleshooting
The installer appeared again after reboot because the ISO remained attached. Ejecting it and restarting resolved the issue.

## Verification
```bash
cat /etc/redhat-release
ip -4 addr
```
Observed RHEL 10.3 (Coughlan), ARM64 kernel, successful login and enp0s1 UP with a DHCP IPv4 address.

## Evidence
Original screenshots reviewed during setup; sanitized uploads pending.

## Next steps
Verify SSH, remote login, administrative access and package repositories.
