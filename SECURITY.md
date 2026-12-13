# Security

## Reporting a problem

Please report security problems privately through [GitHub security advisories](https://github.com/SlowwPok/LogsProcessExplorer/security/advisories/new), not in a public issue.

## Design

- Setup and control happen only over USB from the Windows app. Over Wi-Fi a signed-in phone can read data and save its own card layout; the laptop accepts only known card IDs there. There are no endpoints for device settings, users or PINs.
- The phone signs in with a user and a 4-digit PIN. PINs are stored on the laptop as salted Argon2 hashes and are never sent to the ESP32 for storage.
- 5 wrong tries lock sign-in for 30 seconds per user.
- Sessions are random tokens in `HttpOnly` cookies and can be revoked from the app.
- The ESP32 keeps no logs and no PIN hashes.

## Known limits

- The page is served over plain HTTP on the local network. Anyone on the same Wi-Fi who can capture traffic can read the numbers, the PIN while it is typed, and the session cookie. Use the ESP32's own WPA2 network with a strong password and do not join it to untrusted networks.
- A 4-digit PIN is a convenience lock for a view-only page, not strong authentication.
- Builds are not code-signed. Download only from this repository's Releases page.
