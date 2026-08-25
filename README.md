# .github

Organization-level defaults for [@habilelabs](https://github.com/habilelabs).

## What lives here

| Path | Purpose |
| --- | --- |
| [`profile/README.md`](profile/README.md) | The public organization profile shown at **[github.com/habilelabs](https://github.com/habilelabs)** |
| `profile/assets/` | Brand assets referenced by the profile README (theme-aware hero banners, logo) |

## Editing the profile

Edit `profile/README.md` and push to `main` — the organization page picks it up immediately.

Two things to keep in mind:

- **Images must use absolute URLs.** Relative paths do not resolve when GitHub renders this file on the organization page. Reference assets as
  `https://raw.githubusercontent.com/habilelabs/.github/main/profile/assets/<file>`.
- **The hero banner is theme-aware.** `banner-dark.svg` and `banner-light.svg` are swapped by a `<picture>` element using `prefers-color-scheme`; update both together so light and dark stay in sync.

A mirror of the same content lives in [habilelabs/habilelabs](https://github.com/habilelabs/habilelabs), which uses relative asset paths. If you change one, change the other.
