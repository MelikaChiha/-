# School website + Admin

Layout (one GitHub repo, both sites linked with relative links):
- `index.html`, `data.json`, `uploads/` → the website
- `admin/index.html` → the admin (website has a small ⚙ link to `admin/`, admin has "View website")

Setup
1. Create a GitHub repo, upload everything in this folder, then Settings → Pages → deploy from branch `main` / root.
2. Website: `https://USER.github.io/REPO/` — Admin: `https://USER.github.io/REPO/admin/`
3. GitHub → Settings → Developer settings → Fine-grained token: only this repo, **Contents: Read and write**.
4. Open the admin → ⚙ الإعدادات (Settings) → enter `USER/REPO`, branch, token → Save & connect.
5. Add photos/videos/PDFs to sections, press **Publish changes**. The website updates in ~1 minute.

The admin page is public but does nothing without your token. Don't share the token. To hide the ⚙ link from the website, delete the `<a class="adm">` line in `index.html`.
"# -" 
