# Slate Forge product website

This repository hosts the [Slate Forge product website](https://slate.iiankehn.com/) and preserves the original standalone Android application for historical reference.

**Slate Forge now runs on the web.** Open the current app at [slate-web.iiankehn.com](https://slate-web.iiankehn.com/) or visit the [active development repository](https://github.com/iiankehn/slate-forge-web) for supported features, documentation and releases.

## Website

The product website is static HTML and is served through GitHub Pages. Its source is at the repository root (`index.html`, `404.html`, `assets/` and related files). Preserve `CNAME` and the public URLs.

To preview the site from the repository root:

```sh
python3 -m http.server 8000
```

## Historical Android source

The standalone Forge application and the later [unified Slate Android application](https://github.com/iiankehn/slate-android) are discontinued. They are not active distribution or development targets.

The Android source, prior releases and documentation are preserved here as history. Do not use the old Android build or migration instructions as guidance for the current web app. Keep any existing document exports before retiring an installed historical build.

New development, bug reports and release verification belong in the Slate Forge Web repository.
