# USVisaPhotoCom

Static marketing site with its custom domain in `CNAME`.

## Support page preparation

`support.html` is a local review candidate for the app support link. It opens an email composer only when the visitor selects Contact support; it sends nothing automatically. The page is generated and checked from VisaPhotoApps with `python3 android/scripts/sync_support_sites.py sync` and `python3 android/scripts/sync_support_sites.py check`. Review, committing and publication are separate steps; this note does not assert deployment.

## Android support and privacy update — 2026-11-05

The published Android support page is https://us.visaphoto1tap.com/support.html (website main commit `273a6e3929e72051d975477203493fa19445d3b9`). It provides seven-language support guidance. The published Android privacy policy describes the optional native review flow and is https://us.visaphoto1tap.com/privacy-android.html (website main commit `949f048dfd0ea783357469ed504c0f9d3924fb44`); its canonical source is `VisaPhotoApps/android/play/privacy-android.html`. These published files supersede earlier draft-status notes for the Android policy. The Android app is not publicly released; these website updates do not change app release status. Existing iOS pages and navigation remain separate.
