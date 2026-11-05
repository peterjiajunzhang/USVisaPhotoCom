# USVisaPhotoCom

Static marketing site with its custom domain in `CNAME`.

## Support page preparation

`support.html` is a local review candidate for the app support link. It opens an email composer only when the visitor selects Contact support; it sends nothing automatically. The page is generated and checked from VisaPhotoApps with `python3 android/scripts/sync_support_sites.py sync` and `python3 android/scripts/sync_support_sites.py check`. Review, committing and publication are separate steps; this note does not assert deployment.
