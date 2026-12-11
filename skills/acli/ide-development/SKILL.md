---
name: ide-development
description: "Use when working inside a Cloud IDE: running acli and Drush there, opening or testing the IDE's preview site (*.web.ahdev.cloud) past the Acquia sign-in, verifying a code change, exporting configuration, or committing from the IDE."
license: Proprietary
compatibility: acli>=2.x
metadata:
    category: ide
    platform: "ACE (Acquia Cloud Enterprise)"
    author: Acquia
    version: "1.0.0"
    tags: "acli, acquia-cloud, ide, cloud-ide, drush, preview, config"
    software_requirements: "acli>=2.x"
---

# Developing in a Cloud IDE

> **Platform:** This skill applies to **ACE (Acquia Cloud Enterprise)** subscriptions only.
> To create, open, or delete an IDE, see [IDE Management](../ide-management/SKILL.md).

Use when:
- Running acli or Drush from a shell inside a Cloud IDE
- Viewing, testing, or screenshotting the IDE's preview site
- A `*.web.ahdev.cloud` URL redirects to `id.acquia.com`
- Exporting configuration or committing from the IDE

---

## Detect the Cloud IDE

You are in a Cloud IDE when `REMOTEIDE_WEB_HOST` is set. Its value is the host name of the preview site:

```bash
echo "$REMOTEIDE_WEB_HOST"   # e.g. feea197a-9503-4441-9f49-b4d420b0ecf8.web.ahdev.cloud
```

The IDE runs the application's web server and database itself, so use the tools inside it instead of DDEV or another local stack:

- **Drush:** use the project's own Drush (`vendor/bin/drush`). Its site URI already points to the preview host.
- **acli:** already authenticated as the IDE's owner; do not run `acli auth:login`. In non-interactive shells the `acli` alias is not loaded, so call the wrapper directly:

```bash
/ide/acli.sh ide:info
```

---

## Reach the Preview Site

The preview site at `https://$REMOTEIDE_WEB_HOST` is behind the Acquia sign-in. acli credentials do not work there. Pick the route that fits the task.

### Quick checks with curl (anonymous, from inside the IDE)

The web server listens on plain HTTP on port 80, and the IDE's generated Acquia settings trust the host name `web`:

```bash
curl -s -H 'Host: web' http://localhost/<path>
```

If this returns `400 Bad Request`, the application's `settings.php` probably does not include the Acquia settings file, or it replaces `trusted_host_patterns`.

### A browser, or curl against the public URL

Use the IDE share URL. It lets anyone who has it past the Acquia sign-in, so do not print or log it:

```bash
SHARE=$(/ide/acli.sh ide:share | grep -oE 'https://[^ ]+')
```

1. Open `$SHARE` once with whichever browser tool the user prefers. If none is set up, ask; do not install one unprompted. This sets a `share` cookie that passes the gate for that browser profile. With curl, keep a cookie jar (`-c`/`-b`).
2. To sign in to Drupal (only when the user wants that), open the one-time link from:

   ```bash
   vendor/bin/drush user:login --no-browser --uri=https://$REMOTEIDE_WEB_HOST
   ```

3. Browse `https://$REMOTEIDE_WEB_HOST/...`. Stay on `https://`, because Drupal's session cookie is marked `Secure`.

---

## Change and Verify

- The web server serves the working tree directly, so code edits show up immediately. After adding or changing modules, routes, or services, run the usual Drush steps (`pm:enable`, `updatedb`, `cache:rebuild`); no IDE restart is needed.
- Check pages both anonymously and signed in. If an anonymous request redirects to the sign-in page or returns 403, check the site's access setup first, such as the 403 page setting, role permissions, or modules that require login. Do not assume the code is broken.

---

## Configuration

First find out whether the project keeps configuration in git, and where.

- In a Cloud IDE, `drush status --field=config-sync` usually does **not** point to the repository. The generated Acquia settings file (`/var/www/site-php/<group>/<group>-settings.inc`, loaded from `settings.php`) sets `config_sync_directory` to a folder under `sites/<site>/files/` and stores the repository folder in `config_vcs_directory` (usually `../config/<site>`). The application's own settings can override either.
- Read `settings.php` and the repository to find the directory that is really committed, and check that it holds exported YAML. If the project does not manage configuration in code, leave configuration alone.
- If it does, remember that a plain `drush config:export` writes to the sync directory under `files/`, not the repository. Export to a scratch folder, compare, and copy only the files your change touched. The IDE's database may differ a lot from what is committed.

```bash
vendor/bin/drush config:export --destination=/tmp/cex --yes
diff -r <committed-config-dir> /tmp/cex
```

---

## Git

- The project in the IDE can come from any repository. With the recommended setup it is a clone of the application's Cloud Platform git repository, which some teams build from a separate source repository as a deploy artifact. Signs include a detached HEAD, generated commit messages, and committed build output such as `vendor/`. Before committing, check `git remote -v` and the history, and work out where source changes belong.
- Stage only the files you changed. Leave out anything the environment changed, such as file-mode flips.
- Never commit or share the share URL. `acli ide:share --regenerate` revokes the old one.

---

## Related Topics

- **[IDE Management](../ide-management/SKILL.md)** — Create, open, share, and delete Cloud IDEs
- **[Remote Access](../remote-access/SKILL.md)** — Run Drush on Cloud environments
- **[Pull & Push](../pull-push/SKILL.md)** — Sync code, database, and files with Cloud environments
