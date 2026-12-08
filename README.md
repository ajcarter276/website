# AJ Carter — Personal Portfolio

Static personal site for [ajcarter.me](https://ajcarter.me).

## Local preview

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Why the live site looks blank

GoDaddy currently owns DNS for `ajcarter.me`, and the domain points at **GoDaddy hosting** (`160.153.0.214`), not this GitHub repo. That host is returning an empty 404, so the browser shows a blank page.

Merging code into GitHub does **not** automatically publish to a GoDaddy domain. You have to either:

1. **Point the domain at GitHub Pages** (recommended for this static site), or
2. **Upload these files into GoDaddy’s File Manager** (keeps hosting on GoDaddy)

---

## Option A — Connect this repo with GitHub Pages (recommended)

### 1. Make Pages available for this repo

This repository is currently **private**. Free GitHub Pages works on **public** repos.

- Easiest: **Settings → General → Danger Zone → Change visibility → Public**
- Or keep it private if you have GitHub Pro and enable Pages for private repos

### 2. Turn on GitHub Pages

1. Open https://github.com/ajcarter276/website/settings/pages
2. Under **Build and deployment → Source**, choose **Deploy from a branch**
3. Branch: `master` / folder: `/ (root)` → **Save**
4. Under **Custom domain**, enter `ajcarter.me` → **Save**
5. Wait for DNS check, then enable **Enforce HTTPS** when it becomes available

This repo already includes a `CNAME` file with `ajcarter.me`.

Temporary URL after Pages is on: `https://ajcarter276.github.io/website/`  
(Once the custom domain works, use `https://ajcarter.me`.)

### 3. Change DNS in GoDaddy

GoDaddy → Domains → `ajcarter.me` → **DNS**

**Important:** If GoDaddy Website Builder / “Coming Soon” is published, unpublish it first so it stops owning `www` / `@` records.

Then set:

| Type  | Name | Value                 | TTL  |
| ----- | ---- | --------------------- | ---- |
| A     | `@`  | `185.199.108.153`     | 1 hr |
| A     | `@`  | `185.199.109.153`     | 1 hr |
| A     | `@`  | `185.199.110.153`     | 1 hr |
| A     | `@`  | `185.199.111.153`     | 1 hr |
| CNAME | `www`| `ajcarter276.github.io` | 1 hr |

Delete any old A/CNAME records that still point at GoDaddy website hosting (for example `160.153.0.214` or websitebuilder targets).

DNS usually updates in minutes; can take up to a few hours.

### 4. Confirm it’s connected

```bash
dig +short ajcarter.me A
# should show the four 185.199.x.x GitHub IPs

dig +short www.ajcarter.me CNAME
# should show ajcarter276.github.io.
```

Then open https://ajcarter.me — you should see the portfolio, not a blank page.

---

## Option B — Keep hosting on GoDaddy

1. GoDaddy → your Web Hosting → **File Manager** (or cPanel)
2. Upload everything from this repo root into `public_html` / the site root:
   - `index.html`, `about.html`, `projects.html`, `designs.html`, `contact.html`
   - `css/`, `images/`, `js/`
3. Leave DNS pointing at GoDaddy hosting
4. Make sure `index.html` is in the document root (not a subfolder)

This does **not** auto-update from GitHub. You re-upload after each change (or set up a deploy tool).

---

## Quick checklist

- [ ] Repo has `index.html` at the root (yes)
- [ ] GitHub Pages enabled on `master` **or** files uploaded to GoDaddy
- [ ] Domain DNS points to the same place you’re hosting
- [ ] Old GoDaddy “coming soon” / empty site unpublished
- [ ] HTTPS enabled after DNS verifies
