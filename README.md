# ilovepuppies.com

One static page, no build step. GitHub Pages serves the `main` branch.

- `index.html`: the page
- `Puppies.dmg`: the Mac download. Built, signed and notarized by `scripts/build-mac-dmg.sh`
  in the app's repo; copy the new `build/dist/Puppies.dmg` over this one to release an update.
- `CNAME`: the custom domain
