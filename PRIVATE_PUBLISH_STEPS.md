# VisionMark private publishing steps

1. Developer Dashboard → Add new item.
2. Upload `VisionMark-Annotator-v0.13.2-CWS-FIRST-UPLOAD.zip`.
3. Copy the Item ID assigned by Chrome Web Store.
4. In the Google OAuth client used by VisionMark, add:
   `https://<ITEM_ID>.chromiumapp.org/drive`
5. Fill Store listing using `STORE_LISTING.md` and `assets/`.
6. Fill Privacy using `PERMISSIONS_AND_PRIVACY.md` and the hosted URL for `PRIVACY_POLICY.html`/`.md`.
7. Distribution → Visibility → Private → Trusted testers only.
8. Add your Google Account as a trusted tester in publisher settings if it is not already there.
9. Use `TEST_INSTRUCTIONS.md` for reviewer instructions.
10. Submit for review.

Important: private visibility has the same policy/review requirements as other visibility modes.
