STARK Financial OS 4.1.1 — GitHub Pages upload package

UPLOAD STEPS
1. Open the existing STARK app and use Settings > ดาวน์โหลด Backup JSON.
2. Keep that JSON file in a safe location.
3. Unzip this package.
4. In the GitHub repository root, replace these three files:
   - index.html
   - manifest.webmanifest
   - sw.js
5. Keep the existing icon-192.png, icon-512.png and icon.svg files in the repository root.
6. Commit to the branch/folder used by GitHub Pages.
7. Open the website in iPhone Safari. Check that old transactions, plans, assets and goals remain.
8. In the new app, open Settings > UAT Self-test and run the tests. Keep your original backup until all checks pass.

DATA COMPATIBILITY
- Keeps Local Storage key: stark_command_v3
- Keeps data schema version: 3
- Designed to read the existing STARK v3 data on the same browser/device.
- No cloud sync: data remains local to Safari on this device.

IMPORTANT
- Do not delete the existing icon files.
- Do not clear Safari website data before confirming migration.
- The ZIP does not publish to GitHub; it contains files ready for manual upload.
- Verify the deployed site and run the built-in tests on your actual iPhone after upload.
