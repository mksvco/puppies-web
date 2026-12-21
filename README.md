# ilikepuppies.com

One static page, no build step. GitHub Pages serves the `main` branch.

- `index.html`: the page
- `privacy.html`: the privacy policy, at /privacy
- `Puppies.dmg`: the Mac download. Built, signed and notarized by `scripts/build-mac-dmg.sh`
  in the app's repo; copy the new `build/dist/Puppies.dmg` over this one to release an update.
- `Puppies.apk`: the Android download, signed by Google Play, and `android.json`, its version,
  which the app checks once a day. `scripts/release-apk.sh` in the app's repo updates both.
- `CNAME`: the custom domain
