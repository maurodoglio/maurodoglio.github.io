# Website v2

The Astro source lives in `_v2`, which Jekyll excludes from the existing site.
The generated site is committed under `v2` so GitHub Pages can serve it
alongside the original Jekyll site.

With a compatible Node.js version installed:

```sh
cd _v2
npm ci
npm run build
npm run preview
```

Preview at the loopback URL printed by Astro, followed by `/v2/`. Commit both
source and generated `v2` files when updating the site. The draft includes a
noindex directive and a visible draft notice; remove them only when the content
is approved for a final release.

The package overrides update transitive SVG optimizer dependencies beyond the
versions specified upstream to address npm advisories. Reassess the overrides
when Astro and SVGO update their dependencies.
