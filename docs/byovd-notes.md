# BYOVD notes

**BYOVD (Bring Your Own Vulnerable Driver)**: an attacker loads a legitimately signed driver that contains a vulnerability, then abuses it to gain kernel-level access. A common goal is to terminate EDR and antivirus processes.

## Detection ideas in this repo
- Driver files written to user-writable paths
- Drivers loaded from user-writable paths
- Kernel service creation with `sc.exe`
- Matches against known vulnerable driver hashes (community list: loldrivers.io)
- Security-tool tampering commands and Tamper Protection events
- Correlation of a suspicious driver load followed by tampering on the same device

## Prevention to pair with detection
- Memory integrity (HVCI) and Windows Defender Application Control
- Microsoft's recommended vulnerable driver blocklist
- The Defender attack surface reduction rule that blocks abuse of exploited vulnerable signed drivers
- Tamper Protection enabled on all endpoints

Verify current settings and rule names on Microsoft Learn, as they change.
