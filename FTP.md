cState can run on plain shared hosting (cPanel, Plesk, any server that gives you FTP/SFTP access). There is nothing to install on the server: cState is a static site, so you build it with Hugo and upload the generated files.

## How it works

On Netlify, Cloudflare Pages and similar services, a `git push` makes the platform run `hugo` and publish the `public/` folder for you. With FTP hosting, nobody does that step for you. Every change (a new incident, a resolved incident, a config edit) means:

1. Run `hugo` to rebuild the site into `public/`
2. Upload the contents of `public/` to your web root (often `public_html/` or `htdocs/`)

You can do this by hand, from a script on your computer, or automatically from GitHub Actions. Automating it is strongly recommended, otherwise your status page is only as current as your last manual upload.

**Before you start**, set `baseURL` in your `config.yml` to the address the site will be served from, for example `baseURL: https://status.example.com/`. If you upload into a subfolder, include it: `https://example.com/status/`.

## Option 1: Upload by hand

Good for trying it out. Follow the [manual build steps in the README](https://github.com/cstate/cstate#manual-builds), run `hugo`, then drag the **contents** of `public/` (not the folder itself) into your web root with FileZilla, Cyberduck, WinSCP or your host's file manager.

Upload everything every time, or at least the whole site: adding one incident changes the home page, the history pages, the feeds and the API files, not only one file.

## Option 2: A deploy script on your computer

[lftp](https://lftp.yar.ru/) can mirror a local folder to a server and only send what changed. Save this as `deploy.sh` next to your `config.yml`:

```bash
#!/bin/sh
set -e

FTP_HOST="ftp.example.com"
FTP_USER="your-username"
REMOTE_DIR="/public_html"   # where your site lives on the server

hugo --cleanDestinationDir

# FTP_PASSWORD is read from your environment, so it isn't saved in this file
lftp -u "$FTP_USER","$FTP_PASSWORD" "$FTP_HOST" -e "
  set ftp:ssl-allow true;
  mirror --reverse --delete --verbose public/ $REMOTE_DIR;
  quit
"
```

Then, instead of `git push`, you run:

```bash
FTP_PASSWORD='...' ./deploy.sh
```

Notes:

* `--delete` removes files on the server that no longer exist in `public/`. **Point `REMOTE_DIR` at a folder that only holds your status page**, or it will delete other things in there.
* If your host offers SFTP, use it: replace `"$FTP_HOST"` with `"sftp://$FTP_HOST"`. Plain FTP sends your password unencrypted.
* Install lftp with `brew install lftp` (macOS) or `apt install lftp` (Debian/Ubuntu). On Windows, use WSL, or WinSCP's scripting mode with `synchronize remote`.
* [rclone](https://rclone.org/) works too: `rclone sync public/ myftp:public_html` once you've set up an FTP or SFTP remote with `rclone config`.

## Option 3: Deploy automatically with GitHub Actions (recommended)

This keeps the usual cState workflow: you edit or add an incident (on GitHub, through the CLI, or with a CMS), push, and the site updates by itself. GitHub builds the site and uploads it over FTP.

1. Create your repository from [cstate/example](https://github.com/cstate/example/generate), like for any other host.
2. In the repository, go to **Settings → Secrets and variables → Actions** and add three secrets: `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`.
3. Create `.github/workflows/deploy-ftp.yml`:

```yaml
name: Deploy to FTP

on:
  push:
    branches: [master]   # or main, whichever your repo uses
  workflow_dispatch:     # adds a "Run workflow" button in the Actions tab

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive   # downloads cState into themes/cstate

      - uses: peaceiris/actions-hugo@v3
        with:
          hugo-version: '0.158.0'
          extended: true

      - run: hugo --minify

      - uses: SamKirkland/FTP-Deploy-Action@v4.3.5
        with:
          server: ${{ secrets.FTP_SERVER }}
          username: ${{ secrets.FTP_USERNAME }}
          password: ${{ secrets.FTP_PASSWORD }}
          local-dir: ./public/
          server-dir: ./public_html/   # must end with a slash
          # protocol: ftps             # use this if your host supports it
```

4. Commit the file. Every push to the branch now rebuilds and uploads the site; watch it in the **Actions** tab.

Notes:

* FTP-Deploy-Action keeps a `.ftp-deploy-sync-state.json` file on the server so that later runs only upload changed files. Don't delete it, or the next run uploads everything again (harmless, just slower).
* The action only supports FTP and FTPS. For **SFTP**, swap the last step for an SFTP/rsync deploy action, or run `lftp` as in option 2 with the password from `${{ secrets.FTP_PASSWORD }}`.
* GitLab works the same way: build with Hugo in `.gitlab-ci.yml`, then run `lftp` in the same job.

## Things that are different on FTP hosting

* **Scheduled maintenance and "last updated" times only change when the site is rebuilt.** If you rely on them, add a `schedule:` trigger to the workflow (for example `- cron: '*/30 * * * *'`) so it rebuilds every half hour.
* **Netlify CMS / Decap CMS** needs Netlify's Git Gateway for logins, so it won't work on FTP hosting out of the box. Edit incidents on GitHub, with [cState CLI](https://github.com/cstate/cstate-cli), or with any Git-based CMS that has its own login.
* **Custom headers** in `netlify.toml` or `_headers` don't apply. If your host runs Apache, you can set things like CORS for the read-only API in an `.htaccess` file in `static/`, which Hugo copies to the output.
