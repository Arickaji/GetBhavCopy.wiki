# SSL Certificate Errors

## Symptom

You see this error in the application log:

WARNING | Failed 2026-09-02 : SSL certificate error — please download
the latest version of GetBhavCopy from github.com/AricKaji/GetBhavCopy/releases

SSLError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed:
EE certificate key too weak


## Why this happens

NSE periodically updates their SSL certificates. When this happens, 
older versions of GetBhavCopy that bundle an outdated certificate store 
can no longer verify the connection and refuse to download.

This is a security feature — not a bug in your system.

## Fix — Windows (.exe users)

**Step 1** — Download the latest version of GetBhavCopy:  
👉 https://github.com/AricKaji/GetBhavCopy/releases/latest

**Step 2** — Run the new .exe. The latest version bundles an updated 
certificate store and the error will not appear.

That is all. No technical steps needed.

## Fix — Python / source install users

Run this in your terminal:

```bash
pip install --upgrade certifi
```

Then restart GetBhavCopy.

## Fix — still failing after updating?

If you updated and still see the error, your Windows system certificate 
store may be outdated. Try:

1. Open Windows Update → Check for Updates → install all pending updates
2. Restart your machine
3. Open GetBhavCopy and try again

If the problem persists, please open an issue:  
👉 https://github.com/AricKaji/GetBhavCopy/issues/new

Include the full error text from the log so we can help faster.

## For developers — what changed in v1.2.2

- Session now explicitly uses `certifi.where()` for all HTTPS requests
- Windows exe startup forces `SSL_CERT_FILE` and `REQUESTS_CA_BUNDLE` 
  to the bundled certifi path
- SSL errors now show a human-readable message with a direct link to releases
- Release build checklist updated — certifi is upgraded before every exe build