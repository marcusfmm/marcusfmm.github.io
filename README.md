# marcusfmm.github.io

Links for the QR labels of the Controller app (`app.controller`).

- `.well-known/assetlinks.json`: proves to Android that `https://marcusfmm.github.io/c/...` belongs to
  the Controller app (signing key SHA-256), so the phone camera opens the app directly.
- `404.html`: shown for `/c/<code>` only when the app does not open by itself; has an "Open in Controller" button.
- `.nojekyll`: lets GitHub Pages publish the `.well-known` folder.

No personal data is stored here.
