# Official Website – invincible0918.com

This folder holds the static website for INVINCIBLE / FindSomething. It is plain HTML/CSS with no build step.

| Page | URL | Use |
|------|-----|-----|
| `index.html` | `https://invincible0918.com/` | Studio home page (company intro + game list) |
| `findsomething.html` | `https://invincible0918.com/findsomething.html` | FindSomething page / Marketing URL |
| `courtyard.html` | `https://invincible0918.com/courtyard.html` | Courtyard Pup (working title, in development) |
| `privacy.html` | `https://invincible0918.com/privacy.html` | Privacy Policy URL (App Store Connect, Google Play Console) |
| `support.html` | `https://invincible0918.com/support.html` | Support URL (App Store Connect) |
| `terms.html` | `https://invincible0918.com/terms.html` | Terms of Use / EULA |
| `app-ads.txt` | `https://invincible0918.com/app-ads.txt` | Ad seller verification for LevelPlay |

## Local preview

```powershell
cd Website
python -m http.server 8000
# open http://127.0.0.1:8000
```

## Deploy (GitHub Pages, free HTTPS, no ICP filing needed)

Currently deployed from the repository [invincible0918/website](https://github.com/invincible0918/website) (branch `main`, root), with the custom domain `invincible0918.com` already set.

To update the site, copy this folder's contents into that repository and push. **Do not push it with Git LFS**: this repo tracks `*.png` with LFS, and GitHub Pages serves LFS pointer files instead of images. The website repository's `.gitattributes` turns LFS off.

First-time setup (already done):

1. Create a public GitHub repository (for example `invincible0918/website`) and push the **contents** of this folder to the `main` branch root.
2. In the repository: **Settings → Pages → Source: Deploy from a branch → `main` / root**. The `CNAME` file sets the custom domain to `invincible0918.com`.
3. In Alibaba Cloud DNS (云解析 DNS) for `invincible0918.com`, add:

   | Host (主机记录) | Type | Value |
   |----|----|----|
   | `@` | A | `185.199.108.153` |
   | `@` | A | `185.199.109.153` |
   | `@` | A | `185.199.110.153` |
   | `@` | A | `185.199.111.153` |
   | `www` | CNAME | `invincible0918.github.io` |

4. Wait for DNS to take effect (usually 10 minutes), then tick **Enforce HTTPS** in Settings → Pages.

GitHub Pages is hosted outside mainland China, so no ICP filing is required. If you later move to a mainland China server, complete ICP filing (ICP 备案) first.

## Before submitting the apps

- Store review requires these URLs to be live and reachable. Open each one in a browser first.
- App Store Connect: set **Privacy Policy URL** = `/privacy.html` and **Support URL** = `/support.html`.
- Google Play Console: set **Privacy policy** = `/privacy.html` and the developer **Website** = `https://invincible0918.com`.
- Fill in `app-ads.txt` with the lines from the LevelPlay dashboard. Google Play needs the developer website to match the domain that hosts `app-ads.txt`.
- When the store listings are live, update the store buttons in `findsomething.html` and remove `disabled`.
- If you add ad networks, SDKs or in-app purchases, update the third-party table in `privacy.html` and the effective date.
