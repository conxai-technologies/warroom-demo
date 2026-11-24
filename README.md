# warroom-demo

A static, in-browser demo of ConXAI's War Room (Basic plan), served by GitHub Pages at
https://conxai-technologies.github.io/warroom-demo/.

The whole app is one `index.html` encrypted with [StatiCrypt](https://github.com/robinmoisson/staticrypt):
the app code, its styles and the demo data only exist inside the encrypted payload and are decrypted in
the browser after the password is entered. `404.html` is the same page, so deep links survive a reload.
The files in `assets/` are generic, unmodified PGlite binaries (Postgres compiled to WebAssembly and
two contrib extensions); they contain no demo data.

Every visitor gets their own database in the browser tab, seeded for the current week. Changes are
never sent anywhere and reset on reload. File uploads and imports are not available in the online demo.

**Never commit an unencrypted build.** Only the output of `pnpm demo:build` belongs in this repo.

## Rebuild

In the warroom monorepo:

```bash
DEMO_PASSWORD='…' pnpm demo:build   # writes apps/demo/site/: index.html, 404.html, assets/, .nojekyll, README.md
```

Then replace this repo's files with the new build, dotfiles included (`.nojekyll`), and push:

```bash
cp -R apps/demo/site/. ../warroom-demo/
```
