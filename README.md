# IT Support Runbooks

Step-by-step troubleshooting guides for common help desk issues, written from my CompTIA A+ and Google IT Support coursework. Each runbook follows the same flow: identify the problem, establish a theory, test it, implement the fix, verify, and document.

## Runbooks
- [Password resets and account lockouts](#password-resets-and-account-lockouts)
- [No internet connection](#no-internet-connection)
- [Slow Windows PC](#slow-windows-pc)
- [Printer not printing](#printer-not-printing)

## Password resets and account lockouts
1. Verify the user's identity before resetting anything.
2. Check whether the account is locked, disabled, or the password simply expired.
3. Reset the password and require a change at next logon.
4. Confirm the user can sign in, and remind them of password policy basics.
5. Document the ticket: cause, action taken, and verification.

## No internet connection
1. Confirm the scope: one device or everyone?
2. Check physical layer first — cable, Wi-Fi association, airplane mode.
3. Run `ipconfig` (Windows) or `ifconfig`/`ip addr` (Linux/macOS); look for a valid IP, gateway, and DNS.
4. Ping the gateway, then a public IP, then a hostname to isolate DNS vs. connectivity.
5. Renew the DHCP lease (`ipconfig /release` then `/renew`) or restart the network adapter.
6. Verify browsing works and document the fix.

## Slow Windows PC
1. Ask what changed recently — updates, new software, new hardware.
2. Check Task Manager for CPU, memory, and disk bottlenecks.
3. Review startup programs and disable non-essentials.
4. Confirm enough free disk space; run Disk Cleanup if low.
5. Scan for malware and confirm Windows Update is current.
6. Verify performance with the user and document.

## Printer not printing
1. Confirm power, paper, toner/ink, and no error lights or jams.
2. Check the queue for stuck jobs; clear and restart the print spooler if needed.
3. Verify the correct printer is selected and set as default.
4. Ping the printer's IP (network printers) or reseat the USB cable.
5. Reinstall or update the driver if the printer is not responding.
6. Print a test page with the user and document.

---
*Maintained by James America Jr — CompTIA A+ Certified IT Technician.*
