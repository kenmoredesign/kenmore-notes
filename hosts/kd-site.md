# kd-site

Surveyed 2026-09-30 over ssh as `claude` (uid 1010, groups `claude`, `www-data`, `users`; no sudo). Read-only. No database connection was made. wp-config.php files were only grepped for `DB_NAME` and `table_prefix`. WordPress, plugin and theme versions come from file headers, not wp-cli. Whether a plugin is *active* needs the database, so every list below means "installed".

This is the template/demo host ("KenmoreSite"). It serves the Kenmore Design company site, ten branded demo sites built from templates, several older demo templates and two client sites. Its `kdtemplates/` trees are the source of the sites on wp-eu and wp-asia.

## OS and kernel
- Ubuntu 24.04.3 LTS, **aarch64** (the other two hosts are x86_64 and Ubuntu 26.04). QEMU guest. Uptime 18 weeks.
- Running kernel `6.8.0-117-generic`; `6.8.0-142-generic` is installed and `/var/run/reboot-required` exists, so a reboot is pending.
- 7.5G RAM, 4G `/swapfile` (113M used).
- Users in /home: `claude`, `alex`, `bob`, `mike` (all listable), `toby`, `grisha`, `denisb` (mode 750, unreadable). Shell histories exist for several users and were not read.

## Disk
`/dev/sda1` ext4 75G, **54G used (76%)**, 18G free. This is the only host with real disk pressure.

| Top-level | Size |
|---|---|
| /var | 43G (`/var/www` 42G, `log` 427M, `lib` 335M, `cache` 157M, `backups` 2.2M) |
| /swapfile | 4.1G |
| /usr | 1.9G |
| /home | 1.2G (all `/home/claude`; others are under 60K or unreadable) |
| /tmp | 327M (all `/tmp/claude-1010`) |
| /boot | 113M |
| /srv | 24M (`/srv/kdtemplates`) |
| /etc | 8.2M |

`/var/www/html` breakdown: `kdsites` 33G (of which `_backups` 21G, `dev2` 3.4G, `site` 3.3G, `dev` 3.2G, `dev.zip` 2.7G), `kdtemplates` 6.4G, `clientsites` 1.4G, `webdesign` 593M, `ninjacharge` 84M, `aafx-calculators` 208K, `php-sql-test` 8K. `/var/lib/mysql` is unreadable, so database size is unknown.

## Web server
**nginx 1.24.0 is the live server.** Apache 2.4.58 is installed but `inactive` and `disabled` (its default vhost and `apache2` logrotate script remain). nginx has 27 enabled vhosts; six more files in `sites-available` are not enabled.

**Layout:** `/etc/nginx/nginx.conf` includes `conf.d/*.conf` and `sites-enabled/*`.
- `nginx.conf` sets `limit_req_zone`s (`one` 5r/s, `posts_zone` 2r/s for POSTs) and `ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3` with `ssl_prefer_server_ciphers on`. Vhosts that include certbot's `options-ssl-nginx.conf` get its own protocol list.
- `conf.d/cloudflare.conf` sets the Cloudflare `set_real_ip_from` ranges.
- There are no shared WordPress snippets. Each vhost carries its own rules.

**Enabled vhosts.** All roots are under `/var/www/html/`.

| vhost | server_name(s) | Root | PHP socket |
|---|---|---|---|
| 000-default | `kenmoredesign.com`, `www.kenmoredesign.com` (live company site); `_` catch-all on 80 | `kdsites/site` (catch-all: none, `return 444` since 2026-10-08) | php8.3 `www` |
| dev | `dev.kenmoredesign.com` | `kdsites/dev` | php8.3 `www` |
| dev2 | `dev2.kenmoredesign.com` | none: switched off 2026-10-09, stub returns 410; files in `/var/backups/kenmore-ops/quarantine/kdsites-dev2`, database `kenmore_dev2` still in MySQL | none |
| broker1 | `meridianfx.kenmorefx.com` (also `broker1.kenmorefx.com`, `broker1.78.47.190.199.nip.io`, both 301 to meridianfx) | `kdtemplates/meridianfx` (note: no `/site`) | php8.3 `demos` |
| broker2 | `highpointfx.kenmorefx.com` (+ `broker2.*` redirects) | `kdtemplates/broker2/site` | `demos` |
| broker3 | `atlasfx.kenmorefx.com` (+ `broker3.*` redirects) | `kdtemplates/broker3/site` | `demos` |
| broker4 | `anchorfx.kenmorefx.com`, `broker4.kenmorefx.com` | `kdtemplates/broker4/site` | `demos` |
| broker5 | `lumenfx.kenmorefx.com`, `broker5.kenmorefx.com` | `kdtemplates/broker5/site` | `demos` |
| prop1 | `ascentfunded.kenmorefx.com` (+ `prop1.*` redirects) | `kdtemplates/prop1/site` | `demos` |
| prop2 | `primefunded.kenmorefx.com` (+ redirects) | `kdtemplates/prop2/site` | `demos` |
| prop3 | `vectorfunded.kenmorefx.com` (+ redirects) | `kdtemplates/prop3/site` | `demos` |
| prop4 | `bastionfunded.kenmorefx.com`, `prop4.kenmorefx.com` | `kdtemplates/prop4/site` | `demos` |
| prop5 | `alphafunded.kenmorefx.com`, `prop5.kenmorefx.com` | `kdtemplates/prop5/site` | `demos` |
| premium | `premium.kenmorefx.com` | `kdtemplates/premium/site` | php8.3 `premium` |
| breeze | `breeze.kenmorefx.com` | `kdtemplates/breeze/site` | php8.3 `www` |
| corporate | `corporate.kenmorefx.com` | `kdtemplates/corporate/site` | php8.1 `www` |
| executive | `executive.kenmorefx.com` | `kdtemplates/executive/site` | php8.1 `www` |
| modern | `modern.kenmorefx.com` | `kdtemplates/modern/site` | php8.1 `www` |
| prestige | `prestige.kenmorefx.com` | `kdtemplates/prestige/site` | php8.1 `www` |
| progress | `progress.kenmorefx.com` | `kdtemplates/progress/site` | php8.1 `www` |
| success | `success.kenmorefx.com` | `kdtemplates/success/site` | php8.1 `www` |
| victory | `victory.kenmorefx.com` | `kdtemplates/victory/site` | php8.1 `www` |
| 2sto | `2sto.net`, `www.2sto.net` (client site) | `clientsites/2sto/site` | php8.1 `www` |
| ninjacharge | `ninjacharge.com`, `www.ninjacharge.com` | `ninjacharge/public_html/web` (no WordPress found there) | php8.1 `www` |
| alexey | `alexsherbakov.com`, `www.alexsherbakov.com` (port 80 only, no TLS) | `webdesign/alexey/alexsherbakov` (no WordPress found) | php8.1 `www` |
| kevsqlping | `kevsqlping.kenmorefx.net` (port 80 only) | `php-sql-test` (one `index.php`, 1.8K) | php8.1 `www` |
| dittofeed-kenmoredesign | `ditto.kenmoredesign.com` | none: reverse proxy to `http://127.0.0.1:3000` | none |
| tour (2026-11-17) | `tour.kenmoredesign.com` (static share links, not WordPress) | `kdsites/tour` (owned by `claude`) | none: static only |

- **2026-10-08:** the port-80 catch-all (`default_server`, v4 and v6) used to have `root /var/www/html` and no PHP handler, so any file under the web root, `wp-config.php` and `kdsites/dev.zip` included, was downloadable by IP over plain HTTP. It now returns 444. Backup of the old file: `/root/nginx-backup-20261008/000-default`. Port 443 has no default block; requests by IP fall to the kenmoredesign.com vhost, which executes PHP. Credentials in the exposed files were not rotated as of this date.
- **2026-10-08:** what was reachable, who fetched it, and the files still served by named vhosts (`2sto.net/site.zip` among them) are in `kd-site-exposure-2026-10-08.md`.
- **2026-10-08:** every file-serving server block includes `snippets/kenmore-deny.conf` (dotfiles except `.well-known`, logs, `.sql`, archives). A file that must be downloadable needs an exact-match `location = /name { }`.
- **2026-10-08:** restore points and `dev.zip` live in `/var/backups/kenmore-ops/kdsites/`; `webdesign/chass` and three site zips are in `/var/backups/kenmore-ops/quarantine/` (see its `MANIFEST.txt`). There is no host firewall (`kd-site-firewall-2026-10-08.txt`).
- **2026-10-08:** `claude` is in `adm` and can read `/var/log/nginx/*`.
- Every `*.kenmorefx.com` demo is reached by its brand-name host. The `brokerN`/`propN` names and the `*.78.47.190.199.nip.io` names survive only as 301 redirects to the brand hosts (dated 2026-08-21, per the vhost template).
- **Nothing is listening on port 3000**, so the `ditto.kenmoredesign.com` proxy backend is down. That vhost also references a certificate named `mailautomation.thebestprop.com`, which does not match its `server_name`.
- Six unenabled files in `sites-available`: `site`, `premium.pre-certbot.bak`, `000-default.bak.20260910-215511`, `000-default.bak.20260910-225923`, `dev.bak.20260910-221637`, `dev.bak.20260910-225923`.
- The company site's vhost (000-default) deliberately serves two large installers from the docroot (`location = /Forex-CRM-Setup-1.0.0.exe.zip` and `/Forex-CRM-1.0.0-arm64-mac.zip`). It denies `/wp-content/updraft/` and any `.sql/.zip/.gz/.log/.bak…` path, with the installers as exceptions.

**SSL:** Let's Encrypt via certbot. `/etc/letsencrypt/renewal` holds 32 configs (22 use the `nginx` authenticator, 10 use `webroot`), the 22 with the `nginx` installer. **Corrected 2026-11-17:** the 10 `webroot` configs (the brand demos) have no installer and no hook, so nothing reloads nginx when they renew (see the tour entry below). Renewal is `certbot.timer`. There is one certificate per hostname (no wildcard), including six legacy nip.io certificates (`broker1-3`, `prop1-3`) kept only for the redirects. Live contents and expiry dates were not checked (`/etc/letsencrypt/live` private material needs root).

- **2026-11-17: `tour.kenmoredesign.com`, a static host for share links** (job folder: ops `wordpress/tour-subdomain/`, see its README). Separate from kenmoredesign.com: no WordPress, no PHP, its own docroot `/var/www/html/kdsites/tour` (claude:claude, 755/644, so publishing needs no root), vhost `sites-available/tour` (symlinked in `sites-enabled`) and logs `/var/log/nginx/tour.kenmoredesign.com.{access,error}.log`. First file: `/Multitier-Admin-Tour.html`. `/`, directory URIs, dotfiles and missing files return 404. Every response has `X-Robots-Tag: noindex, nofollow, noarchive, nosnippet` and `Referrer-Policy: no-referrer`, and `.html` adds `Cache-Control: no-cache`. It deliberately has no robots.txt and doesn't include `kenmore-deny.conf`, whose rules return 403. Its `listen` lines match the other vhosts. `nginx -T` showed that the first 443 block (v4 and v6, the implicit 443 default) is the kenmoredesign.com server in `000-default`, and that `tour` loads after it.
  - Cert: LE (ECDSA), issued 2026-11-17 with `certbot certonly --webroot` (HTTP-01 through Cloudflare, proxied, SSL "Full"), expires 2027-02-15. The renewal config carries `renew_hook = systemctl reload nginx` for this cert only, and `certbot renew --dry-run` passes. It started on the snakeoil cert (`snippets/snakeoil.conf`, CN KenmoreSite, valid to 2035; its key is readable by root only).
  - Publish from Ops as claude: `~/ops/wordpress/tour-subdomain/publish-tour.sh <file>` (names matching `[A-Za-z0-9._-]`, atomic rename, public check through Cloudflare).
  - Rollback (switch it off): `ssh root@kd-site 'rm /etc/nginx/sites-enabled/tour && nginx -t && systemctl reload nginx'`. Full removal: also `rm /etc/nginx/sites-available/tour`, `certbot delete --cert-name tour.kenmoredesign.com -n`, `rm -r /var/www/html/kdsites/tour`, the two logs, and the Cloudflare record.
  - Backups: `/var/backups/kenmore-ops/tour-subdomain/etc-nginx-letsencrypt-{before,after}-20261117.tgz` (root, 600; they contain the LE private keys).
  - The baseline (every `server_name` on 80 and 443: status, redirect, cert serial) was taken before, after the bootstrap and after the LE switch. Only the `tour` lines changed. Problems already there before this job: `ditto` 443 502, `progress.kenmorefx.com` 443 500, `kevsqlping` 80 500, and the `brokerN`/`propN.kenmorefx.com`, `alexsherbakov.com` and `kevsqlping` names on 443 fall through to the kenmoredesign.com vhost and 301 to www.
- **2026-11-17: root commands go over a CA-certificate root window.** `approve-root kd-site 30m`, run on the Mac, signs claude's key (`~/.ssh/wp-cert.pub`, key ID `claude-root-kd-site-<time>`); then `ssh root@kd-site <command>` works from Ops until the certificate expires. As with wp-eu, wp-asia and matrix, this replaces "root windows" in a Herdr terminal.
- **2026-11-17: firewall, read as root.** ufw is installed but `ENABLED=no`, and nftables.service is inactive. The live rules (iptables-nft) have an ACCEPT policy on v4 and v6, Tailscale chains and a single DROP for `160.20.109.0/24` (v4). Ports 80 and 443 are open to the world, not only to Cloudflare: Ops reaches the origin directly.
- **Follow-ups found 2026-11-17, not acted on:**
  1. **The webroot certs don't reload nginx on renewal.** The 10 `webroot` renewal configs (alphafunded, anchorfx, ascentfunded, atlasfx, bastionfunded, highpointfx, lumenfx, meridianfx, primefunded, vectorfunded) have no installer and no `renew_hook`, and `renewal-hooks/deploy/` is empty. A renewed cert is only served after some other reload, for example when an `nginx`-installer cert renews in the same run. Fix: add `renew_hook = systemctl reload nginx` to each, or a global deploy hook (left out of the tour job on purpose).
  2. **`8itrade.com` cert expired 2026-09-10** (`certbot certificates`: INVALID: EXPIRED), so the timer's attempts to renew it are presumably failing (the log wasn't checked). `8itrade.com` is served from wp-asia, so this kd-site config is probably stale. Candidate for `certbot delete` after checking.
  3. Ports 80 and 443 are not limited to Cloudflare ranges (see the firewall entry above).

## PHP
CLI PHP 8.3.6. **Two FPM versions run side by side:** `php8.3-fpm` and `php8.1-fpm`. All pools run as `www-data` (no per-site users, no `open_basedir`), unlike wp-eu and wp-asia.

| Pool | Version | Socket | Serves | Settings |
|---|---|---|---|---|
| www | 8.3 | `/run/php/php8.3-fpm.sock` | company site, dev, dev2, breeze | dynamic, `max_children` 30 |
| demos | 8.3 | `php8.3-fpm-demos.sock` | broker1-5, prop1-5 | ondemand, `max_children` 8, idle 10s, `memory_limit` 512M, `max_input_vars` 5000, errors to `/var/log/php8.3-fpm-demos.error.log` |
| premium | 8.3 | `php8.3-fpm-premium.sock` | premium.kenmorefx.com | dynamic, `max_children` 12, same limits as demos |
| www | 8.1 | `/run/php/php8.1-fpm.sock` | corporate, executive, modern, prestige, progress, success, victory, 2sto, ninjacharge, alexey, kevsqlping | dynamic, `max_children` 5 |

Stale file: `/etc/php/8.3/fpm/pool.d/www.conf.bak.20260910-215622`. WP-CLI 2.12.0 is at `/usr/local/bin/wp`.

## Database
MySQL Community Server 8.0.46 (`mysql.service`), listening on 127.0.0.1:3306 and 127.0.0.1:33060 only. `/var/lib/mysql` is unreadable. Database names below come only from `grep DB_NAME` on each wp-config.php. All use `table_prefix` `wp_`.

| Site tree | DB name |
|---|---|
| kdsites/site (live company site) | `kenmore_sage` |
| kdsites/dev | `kenmore_dev` |
| kdsites/dev2 | `kenmore_dev2` |
| kdtemplates/meridianfx (broker1) | `kd_broker1` |
| kdtemplates/broker2 … broker5 | `kd_broker2`, `kd_broker3`, `kd_broker4`, `kd_broker5` |
| kdtemplates/prop1 … prop5 | `kd_prop1` … `kd_prop5` |
| kdtemplates/premium/site | `kd_premium` |
| kdtemplates/breeze (`site` and `site_old`) | `kd_breeze` (shared) |
| kdtemplates/corporate (`site`, `site_old`) | `kd_corporate` (shared) |
| kdtemplates/executive/site | `kd_executive2` |
| kdtemplates/executive/site_old | `kd_executive` |
| kdtemplates/modern (`site`, `site_old`) | `kd_modern` (shared) |
| kdtemplates/prestige/site | `kd_prestige2` |
| kdtemplates/progress (`site`, `site_old`) | `kd_progress` (shared) |
| kdtemplates/success/site | `kd_success2` |
| kdtemplates/victory (`site`, `site_old`) | `kd_victory` (shared) |
| clientsites/2sto/site | `2sto_www` |
| clientsites/2sto/site_old | `kd_executive` (same DB as kdtemplates/executive/site_old) |
| ninjacharge/old | `salescharge` |
| webdesign/chass (`site`, `site_old`) | `chass` (shared) |
| webdesign/gea/site | `gea` |
| premium/_staging/wordpress, gea/original | no wp-config found |

A `site_old` tree and its current `site` tree point at the **same database** in six cases, so the `_old` trees are not independent snapshots. The dev-to-live script comments say dev and live share one MySQL user. Credentials were not read.

## WordPress sites

### Versions
| Tree | WP |
|---|---|
| broker2-5, meridianfx, prop1-5, premium, prestige, success, executive, victory, 2sto (`site`) | 7.1.2 |
| kdsites/site, kdsites/dev | 7.0.6 |
| kdsites/dev2, breeze, corporate, modern (`site`) | 6.9.9 |
| progress/site, victory/site_old | 6.9 |
| premium/_staging/wordpress | 7.0.2 |
| `site_old` trees: breeze, executive, modern, progress 4.9.8; corporate 4.9.16; 2sto 4.9.8 | 4.9.x |
| webdesign: chass (`site` 4.4.14, `site_old` 4.2.4), gea (`site` 4.9.8, `original` 3.1.1) | 3.x to 4.x |
| ninjacharge/old | 3.3 |

### Plugins, themes and mu-plugins (name=version)
Empty versions mean no `Version:` header found, not necessarily an empty folder.

**Company site trio** (`kdsites/site` / `dev` / `dev2`, each about 3.3G): identical plugin families; `site` and `dev` (WP 7.0.6) match, `dev2` (WP 6.9.9) is older.
- site/dev: advanced-custom-fields-pro 6.7.0, better-search-replace 1.4.11, breadcrumb-navxt 7.5.2, broken-link-checker 2.4.14.1, bulkpress 0.3.5, contact-form-7 6.1.7, content-protector 4.3.16, duplicate-page 4.5.9, duplicator 5.0.5, getwid 3.0.2, google-site-kit 1.188.0, head-footer-code 1.5.9, kenmore-translate 1.7.37, megamenu 3.10.8, polylang 3.8.10, polylang-slug-0.2.3, redirect-redirection 1.3.0, robin-image-optimizer 2.0.9, simple-css 1.1.1, svg-support 2.6.1, uk-cookie-consent 3.3.1, updraftplus 1.26.8, wordpress-importer 0.9.6, wordpress-seo 28.6, wp-file-manager 8.0.6, wp-rocket 3.22.0.2, wp-sitemap-page 1.9.6. `site` also has a `wordfence` folder with no version header.
- **2026-10-21:** Polylang is 3.9.0 on site and dev (auto-updated on dev 2026-10-19, reached live with the 2026-10-21 deploy). New translations get `-N` slugs under it until "Fix slugs" is run; see `kd-site-translate-2026-10-21.md`. kenmore-translate is not in git.
- dev2 (older versions of the same set): ACF Pro 6.7.0, better-search-replace 1.4.10, contact-form-7 6.1.5, duplicator 1.5.16, google-site-kit 1.177.0, kenmore-translate 1.7.20, megamenu 3.8.1, polylang 3.8.4, updraftplus 1.26.3, wordpress-seo 27.4, wp-file-manager 8.0.4, wp-rocket 3.21.1, and others; no head-footer-code, plus `broken-link-checker 2.4.8`.
- Themes (all three): `sage` (custom, no version header), twentytwentythree 1.6, twentytwentyfour 1.3, twentytwentyfive 1.3. mu-plugin: `populate-utm-fields.php`.
- **2026-10-23:** Polylang auto-updated again, 3.9.0 to 3.9.1, on dev (2026-10-21 23:12) and live (23:15) separately, after that day's refresh and deploy. Live's files have therefore changed since the last refresh record, so the deploy guard will refuse until dev is refreshed from live again. Auto-updates are still on.
- **2026-10-23 09:05:** plugin and theme auto-updates **turned off on live** (`wp site plugin auto-updates disable --all`; 21 plugins had them on, saved in Ops `~/agent-guide/backup/20261023-www-autoupdates/`; the only theme, `sage`, was already off; core updates untouched). `auto_update_plugins` keeps one stale entry for the removed `wp-file-manager`. dev gets the setting with the next refresh. No kenmore-translate job has run on live since Polylang 3.9.1, so whether new translations still work under it is unproven.
- **2026-10-23:** `llms.txt` in the dev and live webroots (1054 bytes, identical) is Yoast's generated file (`wpseo` `enable_llms_txt` = 1 on both; cron `wpseo_llms_txt_population`). Its links are empty and its sitemap link points at `dev.kenmoredesign.com`: the deploy's rsync copies dev's file to live. nginx has no `md` type in `mime.types`, so `.md` files are served as `application/octet-stream` on dev and live; `.txt` is `text/plain`.
- **2026-10-23:** sage is Sage 9.0.9, not in git (neither is the dev webroot). CSS is prebuilt and enqueued from `resources/assets/` by `app/setup.php`; no build is needed for a template change. The footer partial is `resources/views/partials/footer.blade.php` (widget area `sidebar-footer`, ACF option `footer`, then the contact modals).
- **2026-10-23:** kenmore-translate 1.7.37 translates hard-coded theme text only through its "Theme strings" list (option `kt_theme_strings`, translations in `kt_string_i18n`), by exact substring replacement in the visible text of the page (tags, scripts, styles and comments are set aside first). It honours no `translate="no"`, `notranslate` class or attribute of its own. Its link rewriting touches only internal `<a href>` with a known translation, and skips anchors that carry `lang` or `hreflang`.
- **2026-10-23:** kenmore-translate re-queues a page (all 11 languages) only on a publish → publish save whose md5 of title|content|excerpt changed (`on_transition`, `_kt_source_hash`); an ACF-only change (e.g. `pre_footer_description`) does not re-queue it. Site copy lives mostly in post content and ACF meta, not theme files (About 9327, Home 1830, /guides/ 18810). For WP-CLI content writes use `post update ID - --user=admin` (the wrapper passes stdin): without a user that has unfiltered_html, kses would strip the pages' `<svg>`/section markup.
- **2026-10-23:** theme buttons are `.btn` in `resources/assets/kenmore/css/main.css`: 30px radius, 3px `#FA6C06` border, bold uppercase, 18px/60px tall (14px/47px, 2px border under 992px), hover `#fb8a38`, `.btn:focus{outline:none}`.
- **2026-10-23 12:50:** on dev, kenmore-translate 1.7.37 under Polylang 3.9.1 (with Polylang Slug 0.2.3) creates and links new translations with correct text, but with suffixed slugs (`about-us-2`…) instead of the shared slug; translations it created 2026-10-21 14:08 under 3.9.0 share their slug. The plugin has an admin action `kt_fix_slugs` meant to realign them (not run). About (9327) had no translations at all before (corrected 18:49: /guides/ 18810 already had 11, sharing the slug `guides`); `/xx/about-us/` 301s to the English page on www. The queue runs about one `kt_translate_post` job per 5-minute system-cron tick on dev (`/etc/cron.d/wp-cron-kdsites-dev`; dev has DISABLE_WP_CRON).
- **2026-10-23 18:49:** the slug fix works under Polylang 3.9.1 + Polylang Slug 0.2.3. After the 231-job queue emptied (0 failed), `kt_fix_slugs_batch` was queued for named source IDs (`wp dev action-scheduler action create kt_fix_slugs_batch now --args='[[ids]]' --group=kenmore-translate`, then `action-scheduler run --hooks=kt_fix_slugs_batch`, `cache flush`, `rewrite flush`). It renamed About's 11 translations to `about-us`, core did not re-suffix them, and nothing else changed (full slug list diffed before and after). `/xx/about-us/` and the footer switcher (`#km-lang-switcher`, JS-built `/<lang>` + path links) now land on the translations with no redirect. The admin button `kt_fix_slugs` queues every source page in batches of 25; the worker only renames translations whose slug differs from the source. WP-CLI `eval` is refused by the wp wrapper; translation groups are readable with `post term list <id> post_translations` and languages with `post term list <id> language`. About's Yoast title/description (9327) still say "Since 2006" and "1.5M+", on www too.
- **2026-10-26:** kenmore-translate Theme strings, how they work (read in 1.7.37): the list is option `kt_theme_strings` (one per line, trimmed); translations are `kt_string_i18n` (source => lang => text, autoload off), hand edits locked in `kt_string_locked`. The front end reads only `kt_string_i18n`: on every translated page an output buffer stashes tags, scripts and styles, then `str_replace`s each key as a **substring** of the remaining visible text, longest first. So a short key hits inside longer text ("Copy" would turn the English "Copy Trading" left inside many translated pages into "Copier Trading"), and text around an inline tag must be listed as separate pieces. The worker `kt_translate_strings [lang]` (admin "Translate theme strings") re-translates the WHOLE list and overwrites every unlocked translation. To add strings without touching the existing ones: set the list to the new strings only, run the worker for the 11 languages, then set the list back with them appended (done on dev for the footer block, backup `~/agent-guide/backup/strings-20261026-110912`). About's Yoast title/description fixed on dev the same day. The deploy carries all `kt_*` options (live keeps only `LIVE_KEEP_OPTIONS`).
- **2026-10-26:** Polylang's Kurdish (`ku`) on kenmoredesign.com is tagged `<html lang="ckb">` (Sorani) with no `dir`, but its pages are LTR and the translated text is Kurmanji in Latin script. ar, fa and he are `dir="rtl"`. The footer "Ask your AI" block's prompt and Copy labels are a per-language array in `footer.blade.php` (not Theme strings).
- **2026-10-28:** how the product pages are built (read on dev). `/prop-firm-solutions/prop-firm-dashboard/` (5118) and `/forex-solutions/traders-room/` (31) have **empty post_content**: `views/template-traders-room.blade.php` renders hero, 6-card grid, timeline (ACF flexible `timeline`: `block` / `Get started` / `block 2`), backlinks and closing CTA from ACF fields. The timeline `traders-N.svg` files are connector lines picked by row index (traders-1…7 exist, no traders-8), not step icons. `/forex-solutions/forex-crm/` (421) does the alternating pillars as `.crm-features-section > .container > .crm-feature-card` (CSS `nth-child`: odd = text left, even = image left; the first child also draws `forex-crm-line.svg`, 3492px tall). Templates that print post_content all wrap it in `.brief-section > .container > .wrap-content(.tpg)`; `.tpg` and `.brief-section` rules leak into section markup placed there. `.card-text ul li` bullets come from the site-wide Customizer CSS (`wp-custom-css`). Yoast OG title/description are set on no page; they fall back to title/metadesc. Robin Image Optimizer on dev: auto-optimise on upload (ultra, scheduled), resize to 1000px max, no WebP.
- **2026-10-29:** the agent guide files (`agent-guide.md`, `features.md` in sage `resources/agent-guide/`, and the webroot `llms.txt`) are versioned in ops `kdsites/agent-guide/` (v1.0 baseline = dev as of 2026-10-29, commit 2ba6904; `CHANGELOG.md` one line per version). The repo is the source of truth: dev gets them only through `kdsites/agent-guide/install-dev.sh` (dry run by default, `--run`, `--undo [--run]`; backups `~/agent-guide/backup/<ts>/`, pointer `install-dev-latest`). Not on www until the next deploy.
- **2026-10-29 18:28 UTC:** agent guide **v1.1** installed on dev by `install-dev.sh --run` (ops 6aa3754): agent-guide.md gains section 4a "Agentic features" and links to `/forex-solutions/agentic-forex-crm/` and `/prop-firm-solutions/agentic-prop-firm-crm/`; llms.txt lists both pages. Backup `~/agent-guide/backup/20261029-182824`. Not on www until the next deploy; the two agentic pages 404 on www until then.
- **2026-10-28:** **Agentic Forex CRM page, draft, ID 19488** on dev (`/forex-solutions/agentic-forex-crm/`, parent 10, No Menu Page Template, language `en`, featured image 19470). Hand-built post_content in one `wp:html` block that reuses the rendered markup of the two references, plus a scoped `<style>` that undoes the `.brief-section`/`.tpg` leaks; Block 17 (closing CTA + trust line) comes from the template's ACF fields `pre_footer_*` and `conclusion_text`. Left as draft because `kt_auto` = 1 queues all 11 translations on publish (no per-page opt-out in kenmore-translate 1.7.37). 18 illustrations from imagegen are attachments 19470-19487 (`uploads/2026/10/NN-*.png`). Sources, prompts, media list and checks: ops `wordpress/agentic-forex-crm/`.
- **2026-10-28 (round 2):** facts that bit while fixing 19488. (1) ACF field keys are per template group: `template.no.menu.page` (and `template.menu.hero`, `template.menu-partners`, `template.menu-api`) use group **Content Pages** (5843, keys `field_67e552b0f59d9`… for `pre_footer_title`/`description`/`highlight_text`/`link_text`, `field_67e552ddf59de` for `conclusion_text`); Forex CRM uses "Forex CRM System" (1748) and the traders-room pages "Traders-room" (1963, located on pages 31/3976/5118 only). Values stored under another group's key show empty in the editor and the template. (2) The Customizer CSS (`wp-custom-css`) spaces `.crm-feature-card` by `:nth-of-type(1/3/4/8)` and `:nth-child(2/5/6/8)`, so any page reusing that markup inherits Forex-CRM-specific card margins by position; non-card children must be `div`s to keep the count. (3) `.container` in those sections is not positioned. (4) Demo popups: the header and timeline CTAs use `<a href="#" data-modal="#contacts-modal" class="btn">`; the theme's closing CTA (`accelerate-section`, hard-coded in every menu/no-menu template) opens `#contacts-modal5`, the same form with the caption "Let's Talk Business." (trailing period). (5) The Forex CRM page's dashed line (`forex-crm-line.svg`, shown at >=1200px) does not actually meet its own badges after the second (misses by 49-259px). On 19488 it is redrawn per badge gap from the same path; refit with `fit-line.py` in the job folder if pillar copy changes.

**Broker templates**
- **meridianfx** (kd_broker1): astra-sites 4.7.3, elementor 4.2.2, essential-addons-for-elementor-lite 6.7.3, header-footer-elementor 2.9.2, safe-svg 2.4.0, wpforms-lite 2.0.0.2. Theme astra 4.13.8. mu-plugins (12): kd-broker-sections, kd-contact-form, kd-education, kd-footer-bar, kd-forex-ticker-bottom, kd-forex-ticker, kd-login-style, kd-noindex, kd-platforms, kd-skin, kd-titre-onglet, kd-x-icon.
- **broker2**: same Elementor/Astra stack with latepoint 5.6.10 and sureforms 2.12.3 (no safe-svg, no wpforms). mu-plugins (14): the meridianfx set plus kd-hide-forms, kd-redirects and kd-forex-ticker-inline.
- **broker3**: Elementor/Astra stack with sureforms 2.12.3 and wpforms-lite 2.0.0.2. mu-plugins (14) include kd-atlas-news and kd-hide-forms.
- **broker4**: advanced-custom-fields-pro 6.4.3, elementor 4.2.2, itsulu-plugin 1.5.0, one-click-demo-import 3.4.1, svg-support 2.6.1. Theme itsulu 1.7.0 + itsulu-child 1.0.0. mu-plugins (10): kd-anchorfx-footer/-form/-skin, kd-education, kd-forex-ticker(-bottom), kd-login-itsulu, kd-noindex, kd-platforms, kd-titre-onglet.
- **broker5**: Elementor/Astra stack (astra-sites, elementor, essential-addons, header-footer-elementor, sureforms 2.12.3). Themes astra 4.13.8 and hello-elementor. mu-plugins (5): kd-broker-sections, kd-login-style, kd-noindex, kd-skin, kd-titre-onglet.

**Prop templates**
- **prop1**: same as meridianfx but without safe-svg; mu-plugins (12) identical to meridianfx.
- **prop2**: same plugins and mu-plugins as broker2.
- **prop3**: same plugins and mu-plugins as broker3.
- **prop4**: same as broker4 (mu-plugins 10).
- **prop5**: same as broker5.

**Other templates**
- **premium** (kd_premium): advanced-custom-fields 6.8.6, akismet 5.7, contact-form-7 6.1.6, elementor 4.2.1, kirki 6.1.1, lexend-core 2.5, wordpress-importer 0.9.5. Theme lexend 2.6. mu-plugin `premiumfx-config.php`. `zentro` on wp-eu has the same plugin set minus akismet, at the same versions, with the same theme. Directory owned by user `toby`; also holds `_staging/` (WP 7.0.2 + `wordpress-7.0.2.zip`, 31M), `_backups/`, and three July-31 zips.
- **executive** (kd_executive2): better-search-replace 1.4.10, duplicate-page 4.5.9, kdfx-ticker 0.1, sitepress-multilingual-cms 4.3.2, ultimate-addons-for-gutenberg 2.19.28, wp-file-manager 8.0.4. Themes astra 4.1.5, executivefx 1.0.0. mu-plugins: kd-news, kd-ticker-sombre, kd-titre-onglet, kd-yourfx-band.
- **prestige** (kd_prestige2): better-search-replace 1.4.3, duplicate-wp-page-post 2.9.3, ultimate-addons-for-gutenberg 2.7.4, wp-file-manager 7.2. Theme astra 4.1.8. mu-plugins: kd-forex-ticker(-bottom), kd-news, kd-titre-onglet, kd-yourfx-band.
- **success** (kd_success2): better-search-replace 1.4.3, duplicate-page 4.5.3, kdfx-ticker 0.1, sitepress-multilingual-cms 4.3.2, ultimate-addons-for-gutenberg 2.7.4, wp-file-manager 7.2. Themes astra 4.1.8, successfx 1.0.0. No mu-plugins.
- **victory** (kd_victory): duplicate-page 4.5.9, export-media-with-selected-content 2.1.4, kdfx-ticker 0.1, sitepress-multilingual-cms 4.3.2, ultimate-addons-for-gutenberg 2.20.4, wordpress-seo 26.5, wp-file-manager 8.0.6, wp-rocket 3.10.8. Themes astra 4.1.2, victory 1.0.0. mu-plugins: kd-forex-ticker, kd-news, kd-titre-onglet, kd-yourfx-band.
- **breeze** (kd_breeze, WP 6.9.9): akismet 2.5.7, kenmoreforex 2.0, screets-chat 1.4.3, wordpress-importer 0.6, plus fx_ticker/ticker/ticker2 (no headers). Themes rackhost, twentyeleven 1.5, twentytwelve 1.1.
- **corporate** (kd_corporate): akismet 2.5.7, black-studio-tinymce-widget 1.1.0, kenmoreforex 2.0, kenmorefx 1.0, screets-chat 1.4.3, widget-logic 0.56, wordpress-importer 0.6, wp-rss-retriever 1.3.1, fx-data, main-renew. Theme hostingsquare 1.1.
- **modern** (kd_modern): akismet 2.5.9, always-edit-in-html 1.3, js_composer 3.6.14, kenmoreforex 2.0, new-royalslider 3.1.4, screets-chat 1.4.3, simple-pie-rss-reader_old 1.4.1, wordpress-importer 0.6.1, fx-data, main-renew. Theme mexin-wp, twentythirteen 1.0, twentytwelve 1.2.
- **progress** (kd_progress, WP 6.9): fx_ticker, kenmoreforex, screets-chat 1.4.3. Theme progress.

**Client and old sites**
- **2sto.net** (`clientsites/2sto/site`, `2sto_www`, WP 7.1.2): better-search-replace 1.4.11, contact-form-7 6.1.6, contact-form-cfdb7 1.3.6, duplicate-page 4.5.9, duplicator 1.5.16.1, kdfx-ticker 0.1, svg-support 2.5.16, ultimate-addons-for-gutenberg 2.19.29, wp-file-manager 8.0.4. Themes astra 4.1.5, executivefx 1.0.0.
- **ninjacharge**: live root `public_html/web` is not WordPress. `ninjacharge/old` is WP 3.3 (akismet 2.5.3, all-in-one-seo-pack 1.6.13.8, fancybox-for-wordpress 3.0.1, google-sitemap-generator 3.2.6, simple-301-redirects 1.03, others; theme recloud; DB `salescharge`). It also holds a file named `se.php`; I only confirmed the filename.
- **Not served by any vhost** (no `server_name`): `webdesign/chass`, `webdesign/gea`, `webdesign/centralcleaners`, `ninjacharge/old`, and every `site_old`.

**2026-10-09: removed from every served site** (live, dev, 2sto, executive, victory, prestige, success); dev2 is quarantined; only `victory/site_old` (unserved) still has a copy. Before that: `wp-file-manager` was installed in 9 trees (2sto, dev, dev2, site, executive, prestige, success, victory, victory/site_old) at versions 7.1.6, 7.2, 8.0.4 and 8.0.6. Worth reviewing whether it is needed.

## Cron
No user crontab for `claude`. User crontabs are unreadable to me. In `/etc/cron.d`:
- `wp-cron-kdsites`: `*/5 * * * *` as `www-data`, `wp cron event run --due-now --path=/var/www/html/kdsites/site`, logging to `/var/log/wp-cron-kdsites.log`.
- `wp-cron-kdsites-dev`: `2-59/5 * * * *` as `www-data`, same for `kdsites/dev`, logging to `/var/log/wp-cron-kdsites-dev.log`.
- `sysstat`, `certbot`, `php`, `e2scrub_all`: distro defaults. `/etc/cron.daily` also runs `apache2` (inert), `apport`, `apt-compat`, `dpkg`, `logrotate`, `man-db`, `sysstat`.

No cron exists for the templates, dev2, 2sto or the migration script, so those rely on request-triggered WP-cron. systemd timers are the distro set (`apt-daily*`, `certbot`, `logrotate`, `fstrim`, `sysstat-*`, and so on). There is no custom timer.

## Backups
**No scheduled backup.** There are three manual arrangements:
1. **`/var/www/html/kdsites/migrate-dev-to-live.sh`** (plus `readme.txt`, and `migrate-dev-to-live.OLD`). **Retired 2026-10-21:** renamed `migrate-dev-to-live.sh.retired` (mode 444) after its 10:46 run copied dev's settings over live's; use `~/ops/kdsites/deploy-dev-to-live.sh` (see `kd-site-translate-2026-10-21.md`). `readme.txt` rewritten 2026-10-21 for the new scripts, which are installed next to it. It pushes dev.kenmoredesign.com → www.kenmoredesign.com by hand (`readme.txt` shows `sudo bash … | tee /tmp/migrate-real.log`). Each run first writes a **restore point**, a zip of the live files plus a DB dump, to `kdsites/_backups/live-restorepoint-<date>.zip`, and keeps the newest 8 (`KEEP_BACKUPS=8`). Eight exist: 2026-06-18, 06-19, 07-02, 07-20, 08-12, 08-25, 09-10 and 09-25, each about 2.6G, **21G together** plus per-run logs. The script says it is meant for cron, but no cron entry calls it.
2. **UpdraftPlus backups** inside each company-site tree's `wp-content/updraft/` (Dec 2025 and Feb 2026 sets), **1009M per tree, three identical sets** in `site`, `dev` and `dev2`. nginx denies the path.
3. Ad-hoc zips next to the sites (see the junk list) and `/var/backups` (dpkg metadata only).

No off-host copy is visible. The demo templates, `2sto` and `ditto` have no scheduled backup at all.

## Services and listening ports
Running: nginx, php8.1-fpm, php8.3-fpm, mysql, cron, atd, ssh, tailscaled, rsyslog, unattended-upgrades, multipathd, qemu-guest-agent, polkit, dbus, systemd-networkd/resolved/logind/journald/timesyncd. **No fail2ban, no Redis, no chrony** (timesyncd instead). `/opt/containerd` exists (mode 711, unreadable) but no Docker or containerd service is running.

| Port | Bind | Service |
|---|---|---|
| 80, 443 | all (v4 and v6) | nginx |
| 22 | all | sshd |
| 3306, 33060 | 127.0.0.1 | MySQL |
| 53 | 127.0.0.53, 127.0.0.54 | systemd-resolved |
| 65469, 63668 | Tailscale IPs | tailscaled |
| 3000 | not listening | target of the `ditto` vhost proxy |

## Large files, duplicates and junk candidates (list only, nothing deleted)

**Claude Code leftovers** (existence and size only; contents not read):
| Path | Size |
|---|---|
| `~/.local/share/claude/` (5 versions; `~/.local/bin/claude` → `versions/2.1.282`) | 1.1G |
| ... of which old versions 2.1.272 (217M), 2.1.267 (207M), 2.1.263 (206M), 2.1.261 (206M) | about 836M |
| `~/.claude/` (projects 39M, plugins 7.4M, cache 696K, backups 320K, file-history 36K; includes `CLAUDE.md`) | 47M |
| `~/.claude.json` | 64K |
| `/tmp/claude-1010/` | 327M |
| ... including a 258M DB dump `_restore_db_2026-09-25_132116.sql` (the live company-site DB, from the 09-25 migration) | |
| `/var/www/html/kdtemplates/CLAUDE.md` (25K, in the templates root, not inside any document root) | 25K |
| `/tmp/claude-1010/-var-www-html-kdtemplates-premium/.../scratchpad/CLAUDE.md` | small |
| `~/.cache/claude`, `~/.cache/claude-cli-nodejs`, `~/.npm` | about 72K plus 12K |
| `/tmp/claude-1008/` and `/tmp/cc-socks/` (owned by `toby`, unreadable) | unknown |
| `/tmp/commission.sh` (7.2K, 2026-09-30 21:05, not read), `/tmp/migrate-real.log` (5K), `/tmp/hp.txt`, `/tmp/succ.html` | small |

No separate notes checkout was found.

**Other candidates, largest first:**
| Path | Size | Note |
|---|---|---|
| `kdsites/_backups/live-restorepoint-*.zip` (8) | about 21G | Eight live-site restore points; 06-18 and 06-19 are the oldest. |
| `kdsites/dev.zip` | 2.7G | Zip of the dev tree from 2026-07-20, in the kdsites parent directory. |
| `kdsites/{site,dev,dev2}/wp-content/updraft/` | 3 × 1009M = 3.0G | Same file names and sizes in all three trees; Dec 2025 and Feb 2026 Updraft sets. Not compared by hash. |
| `kdsites/{site,dev,dev2}/Forex-CRM-*.zip` (Setup exe 763M and arm64-mac 101M each) | 3 × 864M = 2.6G | Triplicate. The `site` copy is deliberately served by nginx; the `dev` and `dev2` copies are plain duplicates. |
| `/swapfile` | 4.1G | Not junk; listed for completeness. |
| `kdsites/dev2/` (whole old clone, WP 6.9.9) | 3.4G | Also includes `wp-content-kd.zip` 116M. |
| `kdsites/{site,dev,dev2}/wp-content/cache` | 329M, 296M, 402M (1.0G) | Regenerable (WP Rocket). `kdtemplates/victory/site/wp-content/cache` adds 40M. |
| `clientsites/2sto.zip` | 547M | Dated 2026-07-31. |
| `clientsites/2sto/site_old` | 236M | WP 4.9.8, unserved; also `exec.zip` 66M. |
| `clientsites/2sto/site.zip` (118M) and `2sto/site/site.zip` (46M) | 164M | |
| `clientsites/2sto/site/wp-content/backups-dup-lite` | 144M | Duplicator archive from 2026-07-31. Also `kdsites/dev2/wp-content/backups-dup-lite` 15M. |
| `webdesign/gea` (`site` 238M, `original` 117M WP 3.1.1, `latest.zip` 9.1M) | 364M | No vhost; dated 2018. `gea/site/wp-content.zip` is 103M. |
| `webdesign/chass` (226M incl. `site_old`, several zips and `chass_db.sql` 1.2M dated 2016) | 226M | No vhost. |
| `kdtemplates/*/site_old` (breeze 51M, corporate 56M, executive 236M, modern 106M, progress 137M, victory 185M) | about 771M | WP 4.x or 6.9, unserved. Same DB as the current `site` in six cases. `executive/site_old/exec.zip` is 66M (2019). |
| `kdtemplates/executive/site.zip` (118M, 2026-06-11) and `executive/site/site.zip` (46M, 2023) | 164M | |
| `kdtemplates/premium/` zips (`premiumfx-files-20260731` 60M, `premiumfx-source-20260731` 44M, `premiumfx-db-20260731` 0.4M), `_staging` (94M WP tree + 30M zip), `_backups/` (a pre-search-replace dump) | about 230M | The 2026-07-31 snapshot used to build wp-eu's zentro (see summary). |
| `kdtemplates/success/site/successnew.zip` (39M, 2023), `breeze/site_old/breeze.zip` (12M, 2020) | 51M | |
| `ninjacharge/old` (WP 3.3, 63M), `ninjacharge/git` 9.1M | 72M | Not served. |
| `/home/claude/meridianfxSep4.zip` | 92.3M | Same byte size (96773452) as the copies on wp-eu and wp-asia. Mode 600. |
| `/home/claude/leads Sep11.csv` | 39K | Leads export (personal data likely); contents not read. |
| `/var/log/journal` | 314M | |
| `/var/log/nginx` | 99M | Rotated error logs from `progress` (12M) and `ninjacharge` (7.8M) are the biggest. |
| `/var/cache/apt`, `/var/lib/apt` | 151M, 204M | Regenerable. |
| `/var/log/php8.3-fpm-www.slow.log` | 1.9M | |
| `/etc/nginx/sites-available/*.bak*`, `site`; `/etc/php/8.3/fpm/pool.d/www.conf.bak.*` | tiny | Stale config copies. |
| `/var/www/html/aafx-calculators/` | 208K | From 2020. **World-writable** (mode 777, including the PHP files). No vhost serves it by name. Whether the catch-all host serves it was not traced. |
| `/var/www/html/kdsites/dev3/` (empty) and `kdsites/migrate-dev-to-live.OLD` (12K) | tiny | |
| `/var/www/html/kdtemplates/.htpasswd` | 43B | Dated 2015; not read. |
| `/srv/kdtemplates/` | 24M | Not junk. Its README says it holds the sources and tools that rebuild the demo sites (see summary). Includes `outils/hors-ligne/se.php`, a database search-and-replace tool the README says used to answer 200 without authentication on the public IP and was moved out of the web root. |
| `/boot`: kernel `6.8.0-117` | initrd plus vmlinuz | Running kernel; leave until after the reboot. |

## Could not read without sudo
- `/var/lib/mysql` (database list and sizes), `/opt/containerd`
- `/etc/letsencrypt` private material and certificate expiry
- `/var/spool/cron/crontabs/*`
- `/home/toby`, `/home/grisha`, `/home/denisb`, `/root`, `/tmp/claude-1008`, `/tmp/cc-socks`, `/var/www/html/webdesign/chass/.pki`
- `/var/log/php8.1-fpm.log*` (root-only, mode 600)
- Which plugins and themes are active, and what data the databases hold (DB access needed)
- **2026-10-28 (round 3):** **ACF fields on a draft read from the latest revision in preview.** In ACF Pro, `acf_validate_post_id` (`includes/revisions.php`) swaps the post ID for `acf_get_post_latest_revision()` whenever `?preview` is in the URL, and the only way to see a draft is that preview. ACF copies field meta onto a revision only in a request where `acf/save_post` ran, i.e. an editor save. A `wp post update` (content write via the wrapper) creates a revision with **no** meta, so every ACF-driven section of the template previews blank, even with correct meta on the post itself (19488: closing CTA showed only the hard-coded image and an empty button). It can't be fixed through the wrapper: `wp post meta add/update` on a revision ID writes to the parent (`update_post_meta` resolves revisions), and `eval` is refused. Fixes: one editor "Save draft" after the last wp-cli content write (from a freshly loaded editor), or delete the wp-cli revisions. Published pages are unaffected, because the front end without `?preview` reads the post's own meta.
- **2026-10-28:** Forex CRM FAQ page (7105, `/forex-crm-faq/`, `template.menu-api`): Q&As are hand-written HTML cards in `post_content` (`wp:columns > wp:column > wp:html` with `.item.double > .news-card`, static, no accordion), and the FAQPage JSON-LD is an inline `<script>` in the last `wp:html` block (not Yoast). 11 translations (term 180). The theme's header is `position: fixed` (58–63px) with no scroll offset, so any `#anchor` lands its target under the header (the page's own `#apis` too); give the target `scroll-margin-top`. WP Rocket's page cache on dev is empty (`cache/wp-rocket/` has only `index.html`, responses are `cf-cache-status: DYNAMIC`), and the wrapper has no `wp rocket` command. Updating a published EN page through the wrapper queues all 11 translations (see the kenmore-translate entry above); the part-2 FAQ insertion is prepared in ops `wordpress/agentic-forex-crm/faq/` and waits on that.
- **2026-10-28: standard for saving any English page on dev during the Agentic Forex CRM job (parts 1–3), until Alex runs translations once at the end:** wrap every content save in one ssh call that sets `kt_auto` to 0, runs `post update ID - --user=admin`, and restores `kt_auto` to 1 in an `EXIT` trap. Afterwards check both the setting and the queue: `wp dev action-scheduler action list --hook=kt_translate_post --status=pending --format=count` must be 0, and no new `kenmore-translate` group action may appear (queue is Action Scheduler tables, not posts; `post list --post_type=scheduled-action` shows nothing). Pages saved this way keep a stale `_kt_source_hash`, so the next publish save (editor or wp-cli without the guard) queues all 11 languages. First use: FAQ 7105 insertion, 21:55 UTC, nothing queued. Template in ops `wordpress/agentic-forex-crm/faq/ROLLBACK.md`.
- **2026-10-28 (part 3):** Agentic Forex CRM page 19488 **published** on dev (`/forex-solutions/agentic-forex-crm/`); translations 19497–19507 (fr es ru tr zh ko ja ku ar fa he), all 22 jobs (19488 + FAQ 7105) completed without errors. The kt_auto guard above was only for parts 1–2; from part 3 English saves run normally.
- **2026-10-28:** **The header's Forex Solutions mega panel is not built from menu items**: Main Menu (term 2) item 2031 carries two Max Mega Menu Custom HTML widgets (`custom_html-2` left, `custom_html-3` right; option `widget_custom_html` indexes 2/3, CRLF content; `custom_html-4/5` Prop Firm 4272, `-6/7` Resources 13956) with hand-written `<li>` entries and a `.default`/`.active` media-library SVG pair per icon (hard-coded #6C67AB / #FA6C06; theme CSS swaps them). Separators are inline `border-top` on a `.sub-mega` wrapper. Edit through `wp option patch update widget_custom_html N content` (stdin). All 12 languages use Main Menu; labels are swapped at render by kenmore-translate's Theme strings (`kt_theme_strings` / `kt_string_i18n`, substring replace, longest first, whole page), so a new label stays English unless added there; links are rewritten to `/lang/…` once that translation exists. Widget changes need no Max Mega Menu CSS rebuild (CSS comes from menu/theme settings). Agentic item added between Forex Web Design and FX & CRM Reports; ops `wordpress/agentic-forex-crm/menu/`.
- **2026-10-28:** kenmore-translate gotchas. (1) It saves translations via `wp_insert_post` without `wp_slash`, so **backslashes in source content are stripped**: a `\"` inside inline JSON-LD became a bare quote and broke FAQPage JSON on every translation; use typographic quotes. (2) Inline `<script type="application/ld+json">` is copied untranslated. (3) "Translate now" = 11 × `wp action-scheduler action create kt_translate_post async --args='[ID,"lang"]' --group=kenmore-translate`; drive with `wp action-scheduler run --group=kenmore-translate` (both via the wrapper). (4) Pages with fixed-geometry decoration fitted to English text (19488's dashed line) don't survive translation: longer text moves the badges, RTL mirrors them.
- **2026-10-28:** WP Rocket on dev **started writing page cache at 22:15** (24 files by 22:32, all pages loaded during checks); before that `cache/wp-rocket/` held only `index.html`. Cached copies can serve a stale header menu; purge from the admin bar (no wrapper command).
- **2026-10-28:** **Prop Firm FAQs (6642, `/prop-firm-faqs/`) is a hub, not a Q&A page**: 8 category cards two per row (`.item`, ➡) linking to child pages `/prop-firm-faqs/<slug>/` (General Questions 6585 etc.), which hold the Q&As (one `.item` per row, 💡, own inline FAQPage `<script>`). The hub had no FAQPage JSON-LD and ends with an empty two-column row. On plain `.item` cards the theme's `.news-card .card-footer a::before` covers the whole card, so a card is one link and **with several footer links every click goes to the last one**; only the Customizer's `.item.double` (Forex FAQ cards) turns that off. Agentic Prop Firm CRM section inserted under the kt_auto guard (16 Q&As as 8 two-card rows, `#agentic-prop-firm-crm` with `scroll-margin-top`, its own 16-question FAQPage script, one link per card), nothing queued; then translated on request: 11 × `kt_translate_post [6642,lang]` (actions 376739–376749, all complete, 23:46–23:49 UTC), every translation has the anchor, 16 cards and valid 16-question JSON-LD (the script stays English, as before); fr and ar checked live at 1440/390. Alex: no menu item for this page, the service page links to the anchor. The Agentic Prop Firm CRM page itself does not exist yet (its build stopped at image 07 of 18), so the hub's link to `/prop-firm-solutions/agentic-prop-firm-crm/` 404s until it is published. Ops `wordpress/agentic-prop-firm-crm/faq/`.
- **2026-10-28:** **Agentic Prop Firm CRM page 19550 published** on dev (`/prop-firm-solutions/agentic-prop-firm-crm/`, parent 4268, No Menu Page Template, language `en`, featured image 19532), built block for block from 19488 (same scoped `<style>`, spacers, timeline slots, line method; Content Pages ACF keys for the closing section; Yoast title/metadesc/focuskw only). Created straight to `publish` with `wp post create - --post_status=publish --user=admin` under the kt_auto guard: kenmore-translate's `on_transition` returns before doing anything when `kt_auto` is 0, **including tagging the language**, so the guarded create sets `post term set ID language en` itself (Polylang had not tagged it). Nothing queued; no translations exist yet. 18 imagegen illustrations are attachments 19532–19549, uploaded as `uploads/2026/10/apfc-NN-*.png` (the Forex set already holds `NN-*.png`, so plain names would get `-1` suffixes). Same day, 19488's Block 16 "Agentic Prop-Firm CRM" button now points to 19550 (guarded update; its 11 translations still link `/prop-firm-solutions/` until re-run). Resolved Prop links: Risk Management is 4018 `/prop-firm-solutions/risk-management/` (not 7058, the enterprise child); FAQs hub 6642 `/prop-firm-faqs/`. Ops `wordpress/agentic-prop-firm-crm/` holds sources, prompts, media list, checks and `tools/publish.sh` (guarded create). Two sessions ran guarded saves on dev the same evening (this page and the Prop FAQ job); the guards are not mutually exclusive, so overlapping runs could restore `kt_auto` mid-save. Run them one at a time.
- **2026-10-29:** Agentic page 19488 round 5. The dashed line is now **self-fitting** (inline script in post_content measures the `.card-content::after` badges and sets each stretch's transform; LTR and RTL; hidden below 1240px or on any failure), so translations need no per-language work; `fit-line.py` retired. Translation layout fixes live in the page's scoped `<style>`: grid heading (script shrinks it to fit, no hyphenation), Korean `word-break: keep-all`, strip bullets inside on phones, and RTL slick slider (theme bug: slick's `[dir=rtl] .slick-slide{float:right}` matches `<html dir=rtl>` and sends the slides off-screen — the Prop Dashboard's Arabic/Persian/Hebrew mobile timeline is blank for the same reason, unfixed there). kenmore-translate leaves inline `<script>`/`<style>`/SVG markup untouched in translations (verified byte-identical on all 11).
- **2026-10-29:** `kt_lang_css` (per-language CSS) sets `.missions-section .pc-title{hyphens:auto}` for fr and ru site-wide (with 4rem / 3.5rem); that is what hyphenates grid headings in those languages on every page using that section.
- **2026-10-29:** Translated H1s/titles are **not stable across re-translation runs** (fr H1 went "CRM Forex agentique" → "Agentic Forex CRM"; most `post_title`s keep the English product name). Menu label "Agentic Forex CRM" added to Theme strings with each language's current H1 (locked in `kt_string_locked`); the swap is page-wide visible text, longest phrase first.
- **2026-10-29:** WP Rocket on dev serves cached pages again; checks need a query string (`?nc=…`) to bypass it. Purge from the admin bar after menu or content changes.
- **2026-10-29:** The theme's `timeline-section.traders-room` steps are positioned with physical left/right per step and breakpoint and do not mirror under `dir=rtl` (step-7's absolute text lands on its image). On 19488 they are mirrored with `direction:ltr` + `transform:scaleX(-1)` on the step row and counter-flipped text/image/time label (scoped style, RTL-only); the Prop Dashboard and Trader's Room timelines in ar/fa/he still have the theme behaviour.
- **2026-10-29:** Cloudflare caches **404s** for dev uploads (`cache-control: max-age=691200`, 8 days): requesting an image URL before `wp media import` creates it (e.g. a staged-page check) leaves the bare URL 404 at the edge although the file is on disk. No purge tool on the box; reference it with a query string (`?v=1`) or ask Alex to purge. Agentic Prop Firm CRM 19550 synced to the 19488 round-5/6 `<style>` and self-fitting line script; 02 redone as `apfc-02-upgrade-v2.png` (19587, src `?v=1`), old 19533 left in the library unused.
- **2026-10-29:** **kenmore-translate swallows content after a literal tag inside an HTML comment.** Its front-end buffer sets scripts/styles aside by matching tags in the raw HTML, comments included: 19550's header comment said "the closing `<script>`", so on every translation everything from there to the real `</script>` became one `<!--KT_NT_n-->` placeholder that was never restored (page body empty; English unaffected). Keep `<script>`/`<style>` text out of comments in post_content. Fixed, re-translated.
- **2026-10-29:** **Agentic Prop Firm CRM translated**: 19590–19600 (fr es ru tr zh ko ja ku ar fa he), shared slug `agentic-prop-firm-crm`; Prop Firm FAQs hub 6642 re-translated in the same run so its section links to `/<lang>/prop-firm-solutions/agentic-prop-firm-crm/`. 33 `kt_translate_post` jobs (376772–376804), 0 failed. Theme-strings phrase "Agentic Prop Firm CRM" added (`kt_theme_strings`, `kt_string_i18n` = each translation's `post_title` after the final run, locked). Sweep (Forex `sweep.js`) on all 11: nothing beyond English baseline except a zh false positive (line break at "WhatsApp、"); line self-fits on all 11, RTL mirror OK. No menu item exists for this page (Alex). Ops `wordpress/agentic-prop-firm-crm/translate/`.
- **2026-10-29:** Prop Firm Solutions mega panel (Main Menu item 4272) = Custom HTML widgets `custom_html-4` (left) / `custom_html-5` (right), same mechanism as Forex. Added "Agentic Prop Firm CRM" first in the right column (relative href like its neighbours, robot-head icons 19495/19496) and removed the right column's invisible `visibility:hidden` placeholder row that had padded it to six; fixed labels "Leaderboads"/"Multi-Level Affilites". The phrase list keyed on both typos: key renamed to "Leaderboards", "Multi-Level Affilites" dropped (the correct "Multi-Level Affiliates" key already existed, so ar etc. now show that key's text). Separators align at 1440; at 390 the right one sits 2px lower because two right-hand labels wrap vs one on the left. **`wp option patch update … < file` trims the stdin value** (leading/trailing whitespace); pass `--format=json` with a JSON-encoded string to store it byte-exact. `kt_theme_strings` has mixed CRLF/LF lines; edit it in place. Ops `wordpress/agentic-prop-firm-crm/menu/`.
- **2026-10-29:** `template-solutions.blade.php` (Prop Firm Solutions 4268, Forex Solutions) has an ACF one-column slot, repeater `kinds_1` (field_5f0c46e0291fe; sub-fields title/image/description/functions/button, all wysiwyg except image and link), rendered as `.blue-card.big` between the two-card `kinds` row and the `kinds_2` slider. On 4268 it was empty until the "AI Agents for Your Prop Firm" panel (row 0; scoped `<style>` inside the description). Note the template repeats `id="item2-0"` for `kinds_3` too; scope CSS as `#cards #item2-0`. ACF wysiwyg runs wpautop: an `<img>` next to a `<style>` inside a `<figure>` gets wrapped in `<p>`.
- **2026-10-29:** The wp wrapper refuses `eval` ("can print credentials or run arbitrary code"). When an EN page with shared-slug translations is a draft, its English URL 301s to the French translation (Polylang resolves the path to the fr page).
- **2026-10-29:** kenmore-translate on ACF template pages (e.g. 4268) re-translates **every** ACF text field on each run, not only new ones, and leaves `<img alt>` inside wysiwyg fields in English. To run your own jobs without draining someone else's, `action-scheduler action run <id> …` by ID. `kt_lang_css` ru shrinks `.img-icon-section .news-card .card-caption` to 22/24px (badge overflow fix).
- **2026-10-29:** Forex Solutions (page 10, template-solutions) differs from 4268: `kinds` has four rows in one flex list (CRM, Trader's Room, Multi-Level IBs, MAM/PAMM) and `kinds_1` row 0 is already "Forex Payment Systems" (below the list). The "AI Agents for Your Brokerage" block (→ 19488) is therefore `kinds` **row 4** (appended under the kt_auto guard, `kinds` 4→5, rows 0–3 untouched), shown between rows 1 and 2 by flex `order` from a scoped `<style>` in its description (DOM order stays CRM, TR, IB, MAM, block). `kinds` cards are `.blue-card.multi-level` with a whole-card `<a>` the parser closes at the inner `.btn`. An empty ACF image on a `kinds` row renders `<img src="">` with no PHP warning on dev. Page 10 has duplicated meta rows for `kinds_2_*`/`kinds_3_*`; `kinds_4` is a separate empty repeater. **Saving an ACF template page queues no translation** (`_kt_source_hash` = title|content|excerpt): use 11 × `action-scheduler action create kt_translate_post async --args='[ID,"lang"]' --group=kenmore-translate`, then run them by ID (376838–376848, all complete). Translations: fr 11117, es 11118, ko 11119, ru 11120, zh 11121, ja 11122, tr 11123, ku 12841, ar 17339, fa 18041, he 18059. Ops `wordpress/agentic-forex-crm/overview/`.
- **2026-10-29:** Home page (1830, template-custom → `partials/content-home.blade.php`) is all hard-coded sections fed by ACF; post_content was empty on 1830 and its 11 translations (fr 18507, es 18508, ru 18509, tr 18510, zh 18511, ko 18512, ja 18513, ku 12873, ar 17393, fa 18149, he 18150). **Dev partial edited (user-approved)**: one line between `.solutions-section` and `.stats-section` prints post_content when non-empty, in `section.home-agentic-section`; **www's partial is still the old one, so the deploy must include it**. The "Agentic CRM" block lives in 1830's post_content (wp:html + scoped style) and is translated like any page (save → 11 jobs). Yoast now takes og:image from that content's image (none before). `.solutions-section` is `display:none` ≤767. Robin did not resize a 1600px PNG upload (19688). Ops `wordpress/agentic-forex-crm/home/`.
- **2026-10-29:** Home page partial changed again on dev (user-approved): post_content is split on `<!-- kd:after-partners -->`; the part before prints after `.solutions-section` (Agentic CRM block), the part after prints in `section.home-cases-section` right after `@include('partials.partners')` (case-studies carousel "Real Brokers. Real Numbers."). Without the marker everything prints in the original spot. **www's deploy must carry `partials/content-home.blade.php` (dev md5 3ee4b967…)**, or neither block shows on www. The marker survives kenmore-translate. Case studies are at `/case-studies/` (9640, H1 "Success Stories"); `/success-stories/` 404s on dev. Running many Playwright checks against dev in parallel gets page-load timeouts and Cloudflare 429s. Ops `wordpress/agentic-forex-crm/home/case-studies/`.
- **2026-10-29:** Home logos row: binarystation (attachment 189) removed from the `partners` ACF gallery on 1830 and its 11 translations (each holds its own copy). Dev `partials/partners.blade.php` now prints a static, evenly spaced `.partners-row` (one row ≥576px, 2×2 below) **only when the include passes `partners_row`**, which `content-home` does; other callers (`page.blade.php`, `template.menu.blade.php`, e.g. `/privacy-policy/`) keep the slick `.partners-slider`. **www's deploy must carry `partials/partners.blade.php` and `partials/content-home.blade.php`** (dev md5 f05268a5… / 669c0db0…). Ops `wordpress/agentic-forex-crm/home/logos/`.
- **2026-10-29:** **YouTube iframe_api removed on dev (www still has it until the deploy).** sage `app/setup.php` enqueued `//www.youtube.com/iframe_api` on every page; its 4th argument `true` was the version, so it loaded render-blocking in `<head>` and set six YouTube cookies (`__Secure-YEC` rejected by Firefox as cross-site Lax, the rest stored, before any consent). Nothing used it: `scripts.js`' `createVideo`/`[data-video-modal]`/`.video-block` code had no matching markup anywhere (now deleted). `app/filters.php` now rewrites `youtube.com/embed/` to `youtube-nocookie.com/embed/` on oEmbeds, the_content, ACF and Passster's unlock response (`passster_compatibility_actions`; Passster returns protected content raw by REST and injects it with JS, bypassing the_content). WP Rocket's YouTube preview accepts nocookie URLs. Real YouTube embeds: Demo Videos 1728 (Passster-protected) and two blog posts (KYC 3328, multi-tenant 3958) with translations. Ops `wordpress/youtube-api/`.
- **2026-10-29:** WP Rocket on dev caches only requests with the `pll_language` cookie (`$rocket_cache_mandatory_cookies` in `wp-rocket-config/`), so a cookieless first visit is never cached; send `-b pll_language=en` to build or test a cached copy. Cloudflare serves theme assets enqueued without a version (`resources/assets/kenmore/js/*.js`) with a 10-year max-age, so edits to them need a Cloudflare purge to reach visitors.

### dev: mobile fixes on the agentic pages and mega menu (2026-10-30)
- WP Rocket on dev keeps a **separate mobile cache** (`index-mobile-https.html` per page). Check phones with
  real device emulation and without a cache-buster as well as with one.
- Max Mega Menu mobile breakpoint is 767px. The Forex (custom_html-2/3) and Prop (custom_html-4/5) panels now carry
  a scoped `<style>` (prepended to custom_html-2 and -4) that makes both columns one shared-row grid on phones.
  The widgets are shared by all 12 languages; a change to them shows on every page, so purge all of WP Rocket.
- kenmore-translate re-queues all languages on **any** save of a source page (publish to publish too) when
  md5(title|content|excerpt) differs from `_kt_source_hash`. After patching translations by hand, set the hash.
  Details: ~/ops/wordpress/agentic-forex-crm/mobile/ROLLBACK.md.

### kdsites deploy guard and record (2026-10-30)
- The deploy guard stopped on 2026-10-30 09:55 on live-only changes since the 23 Oct refresh record: 802 files,
  all auto-updates (core 7.0.8 on 28 Oct, core and plugin language packs, wp-content/upgrade/index.php), all
  byte-identical on dev; core, plugin and language versions equal on both. `claude` cannot read
  /var/backups/kenmore-ops/kdsites (refresh records, deploy work dirs, logs): root only.
- Neither script could refresh the record alone (deploy: `[--run]` only, record written in its step 6;
  refresh-dev-from-live.sh rewrites the record but wipes dev). Draft `deploy-dev-to-live.sh --refresh-record [--run]`
  and an updated readme.txt in /srv/incoming/kenmoredesign/review/deploy-refresh-record-2026-10-30/; both were
  installed on kd-site 2026-10-30 10:27 UTC (corrected 2026-11-02; this line used to say "not installed").
- dev has mu-plugin wp-content/mu-plugins/kd-no-translation-autoupdate.php (filter auto_update_translation false):
  no language-pack auto-updates. Live's copy is Alex's to add; the deploy mirror would delete a live-only copy.
  Core auto-updates stay on, so a security release can still stop the guard.
- A `refresh-dev-from-live.sh --run` started 09:55 was cancelled at step 2 (dev backup zip); its handler left dev
  unmodified, out of maintenance, cron entry back.
- **2026-11-02: script drift.** kd-site's `deploy-dev-to-live.sh` (with `--refresh-record`) had not reached the ops
  repo; ops now matches the host byte for byte (ops 60e1ebd, sha256 a3a08676…). The host's `readme.txt` (same
  10-30 change: "IF THE GUARD STOPS" steps) still differs from ops `kdsites/readme.txt`, and
  `deploy-dev-to-live.dry-run.txt` in ops predates the flag (regenerating it needs root). `refresh-dev-from-live.sh`
  and `restore-live-settings.sh` match. Compare sha256 host vs ops before relying on the ops copy.
- **2026-11-02: a deploy rewrites the record in place.** Step 6 updates the record dir named in `last-refresh`, so
  `refresh-record-2026-10-23_120724` held the state after the 2026-10-30 deploy (live has dev's 10-30 pages), not
  the 23 Oct one. The guard's terms line is three bare counts (terms, term_taxonomy, term_relationships); postmeta
  and options are not checked at all.
- **2026-11-02: guard stop, `terms 489 489 7455 -> 7456`. An auto-draft on www trips it.** Opening Posts > Add New
  creates an `auto-draft` row (excluded from the guard's posts line) and Polylang immediately gives it the default
  language, a `wp_term_relationships` row (term_taxonomy 102, `language` `en`) that the terms count does see. Here:
  live object 19814, auto-draft by `denis` (title "Черновик", ru_RU), 2026-10-30 10:57:56 UTC, empty, no meta;
  core's daily `wp_delete_auto_drafts` removes it once it is 7 days old (first run after 2026-11-06 10:57), which
  moves the count back and trips the guard the other way. Do not copy such a row to dev: IDs collide (dev's 19814
  is a revision of fr 18954). Alex decided to accept the difference: `deploy-dev-to-live.sh --refresh-record` (dry
  run, check the only db line is the terms count and there are no file lines), then `--run`, then deploy.
  `denis` also opened the KPI post 18933 editor on **www** 2026-11-02 19:29 UTC (edit lock only, no save). Edit locks
  are postmeta, so the guard misses them. Live is readable with `sudo /usr/local/lib/kenmore-ops/wp site db query`
  (SELECT only); diff live vs dev postmeta with dev's values `REPLACE`d dev.->www. (same length, so serialized
  values stay valid), SQL sent on stdin to avoid quoting errors.
- **2026-11-02:** contact forms and SendPulse (read on dev). Every lead form (the `/contact-us/` page form and the `#contacts-modal`…`modal5` popups) posts `action=send_message` to admin-ajax, handled by `send_message()` in sage `app/actions.php`, the only SendPulse code in wp-content (CF7 is not involved). Each POST is logged in `leadlog_<db name>` first. The lead owner was `SENDPULSE_RESPONSIBLE_ID` from wp-config.php (client id/secret are still read from there). On dev it is now the theme constant `KD_SENDPULSE_RESPONSIBLE_ID` = 9387762 (Alex), because the deploy keeps live's wp-config.php. www still uses the wp-config value until the next deploy. Job folder: ops `wordpress/fix-contact-sendpulse-kpi/`.
- **2026-11-02:** the contact page's WhatsApp button is ACF repeater `social` (`social_0_link`) on page 7 and on each of its 11 translations, not a theme string. Changed on dev from `wa.me/16173814194` to `wa.me/16178580644` (the number it had before, per page 7's revisions). Row 1 (`social_1_link`) is Telegram, changed on dev the same day from `t.me/KenmoreDesignLLC` to `t.me/KenmoreDesign`. The agent guide was brought in line the same day (v1.2, below).
- **2026-11-02:** "translation not showing" on posts from 2026-07/08 is usually suffixed slugs, not missing Polylang links: the switcher goes to `/<lang>/<english path>/`, which 301s to English when the translation is `…-8`. Still suffixed on dev: 18931, 18932, 18588 (all 11 each), and single ones on 3100, 2362, 2300. Orphan non-en posts outside any group: 18964 (ko duplicate of 19003), 18699 fr, 18693 ku. Group of pages 19017/19018/19019 holds three `en` posts. User `denis` was renaming KPI slugs by hand in wp-admin on dev the same day.
- **2026-11-02 19:57 UTC:** KPIs post 18933 slugs fixed on dev (ja 18968, ku 18970, ar 18973, fa 18974, ko 19003) with `kt_fix_slugs_batch` for `[[18933]]` only; all 11 switcher links land directly. Caveat for any slug fix: core's old-slug redirect matches on slug alone, so when two translations once had the same `-N` (here fr 18954 and ko 19003 both had `-2`), `/ko/…-2/` landed on the French post. Check `_wp_old_slug` collisions after renaming; here fixed 20:05 by deleting fr 18954's `-2` row (on www `-2` was ko's live URL).
- **2026-11-02 21:47 UTC:** agent guide **v1.2** installed on dev by `install-dev.sh --run` (ops e4ea26b): section 10 contact line now WhatsApp `wa.me/16178580644`, Telegram `t.me/KenmoreDesign`. Backup `~/agent-guide/backup/20261102-214718`. Not on www until the next deploy.
- **2026-11-03:** Calendly on dev `/demo/` (1733). Before: the content was a Preformatted block with `[schedule]` (sage `resources/functions.php` `schedule()`). That echoes ACF option `success_message`, a widget.js inline embed (`45min?primary_color=ff6900`, 700px), plus a broken `formv3(data)` script that threw a syntax error on every load. The same option is what `send_message()` returns after every lead form, so editing it changes the post-form flows too. Now 1733 has a Custom HTML block: the canonical embed with `hide_gdpr_banner=1`, `data-resize="true"`, inside `.kd-calendly` with an inline `<style>` that at ≥1200px sets width 1160 and iframe min-height 800. Calendly facts measured: the large layout needs a parent >1101px (1100 stays stacked), and its card leaves the left column scrolling unless the frame is ≥800px tall. Sage `style.css` is served with a 10-year max-age and `?ver=`=WP version, so edits to it don't reach returning visitors. The option is unchanged, and the 11 translations were queued for re-translation. Not on www until the next deploy. Ops `wordpress/calendly/`.
- **2026-11-03:** Calendly prefill after the lead forms, on dev. sage `app/actions.php` `send_message()` now appends `first_name`, `last_name`, `email`, `a1` (message), `a2` (im_type mapped by `KD_CALENDLY_IM_LABELS`: telegram→Telegram, whatsapp→WhatsApp, phone→Mobile Number) and `a3` (im, else phone) to the `data-url` of the returned `success_message` snippet. The option itself is unchanged. Calendly slots, tested: a1 is the message, a2 is the messenger dropdown (exact label only), a3 is the ID. Calendly dropdown labels on that date: WhatsApp, Telegram, Mobile Number. The phone remap in the handler clears `im_type`, so a2 is captured before it. **Dev form submissions create real SendPulse contacts and email hello@kenmoredesign.com**: TEST leads 30–34 (SendPulse 44504695/715/719/729/768). The post-form embed still shows Calendly's cookie banner (no `hide_gdpr_banner` in the option), which covers Schedule Event on phones. `modal--booking-success` is only ever removed (scripts.js `hideModal`); nothing sets or styles it. On phones the header Book a Demo is in the burger menu, and the visible popup trigger is "Request a Demo" (`#contacts-modal5`). Not on www until the next deploy. Ops `wordpress/calendly/REPORT-phase2.md`.
- **2026-11-03 (wrap-up):** `send_message()` on dev now unslashes `$_POST` once at the top (SendPulse, the lead email and Calendly all read the same values; before this, `O'Brien` reached them as `O\'Brien`), adds `hide_gdpr_banner=1`, and adds `data-resize="true"` to the returned embed. **widget.js auto-resize is not per iframe:** every resize listener sets its own container from any `calendly.page_height` message. On /demo/ the popup embed therefore resizes the page's own embed (at 390 it was left at 767px and scrolling inside after closing the popup). Open decision, see ops `wordpress/calendly/REPORT-wrapup.md`. **kenmore-translate is down: OpenAI 429 "no credits remaining"** (1733's 11 jobs, 18933's 8). Translated /demo/ pages still use `[schedule]`. TEST lead 37 (SendPulse 44505099). Leadlog 35 and 36 (15:25–15:26) are someone else's. `deploy-dev-to-live.sh` carries both wp_posts (all prefixed tables) and the theme (rsync, only config and cache excluded), but doesn't purge WP Rocket's page cache (only `wp cache flush`).
- **2026-11-03 (Phase 3):** Calendly webhook on dev. sage `app/actions.php` registers `POST /wp-json/kd/v1/calendly` (signature key: `KD_CALENDLY_WEBHOOK_SIGNING_KEY` in each site's wp-config.php; dev has one, www not yet). For invitee.created it looks the SendPulse contact up by email (`/contacts/get-list-by-email`, retries ~60 s), creates it only if still missing, and adds a SendPulse task (account has one task board) due at the meeting start. /demo/ embed bookings (`utm_source=kd-demo-page` on 1733's data-url) also get leadlog + lead email via `kd_process_lead()`, which `send_message()` uses too. invitee.canceled → "Cancelled" task. Run log: option `kd_calendly_webhook_log`. **Calendly subscriptions on the account (user scope):** SendPulse's own integration `efe82088…` (active, invitee.created/canceled; per Alex it creates/updates the contact by email with name and email only), `d9ba2245…` (disabled), and dev's `2f45c4d4…` (to be deleted before the deploy). widget.js merges params as page UTMs < data-url params < options, so a data-url `utm_source` beats the visitor's. **Cloudflare answers 1010 to Python-urllib's user agent** on dev. TEST: SendPulse contacts 44511397, 44511407, tasks 934808–934813, leadlog 38–40. Ops `wordpress/calendly/REPORT-phase3.md`.
- **2026-11-03 23:10:** **kenmore-translate 1.7.38 on dev, provider codex-lb**; 23:19–23:33 first run: 1733 × 11 and 18933 × 8, 0 failed, 828 s, translated /demo/ copies now carry the `utm_source=kd-demo-page` embed (Alex's self-hosted relay on Jenny, `https://jenny.tail768f53.ts.net/v1/chat/completions`, model `gpt-6.1-terra`; kd-site reaches it over the tailnet). New Provider value `codexlb` with its own options `kt_codexlb_endpoint/model/key`; OpenAI's `kt_api_key`/`kt_model` untouched. `response_format` omitted for codex-lb (it 400s on json_object). **Correction: the plugin has no DeepSeek fallback**, one provider per run. Test 6617 → fr 10506 OK. live is still 1.7.37 and the deploy carries `kt_*` options: settle that before deploying. Revert, curl and backups: `kd-site-translate-codexlb-2026-11-03.md`.
- **2026-11-04 (Calendly final fixes, dev only):** SendPulse task board 155484 has custom task fields Messenger (4203), Messenger ID (4204), Message (4205), all text (type 0); the webhook fills them on every task and reads each task back to confirm (run log `task_fields.stored`). Field definitions are cached in the transient `kd_sendpulse_task_fields`. sage `resources/assets/actions.js` now preloads Calendly in a hidden iframe on the first focus of a lead form (not on /demo/) and covers Calendly boxes with "Loading calendar…" until `calendly.event_type_viewed`. /demo/ (post 1733) embeds a plain iframe in the page HTML (box class `kd-calendly-box`, never `calendly-inline-widget`: the popup's widget.js tries to build every such div and fails on one without data-url), with its own `e.source`-checked resize listener. Every save of 1733 queues 11 kenmore-translate jobs (kt_auto=1); script bodies are left untouched by the translator. Calendly's webhook user agent is `Calendly` and passes Cloudflare. dev nginx logs (`/var/log/nginx/dev-access.log`) are readable by claude (group adm).
- **2026-11-04 (intl-tel-input, dev only):** the lead forms' messenger-ID field (`input[name=im]`, every `form.contact_form`, page and modals) uses intl-tel-input 29.5.10 while the type is WhatsApp or Phone. It is self-hosted in sage `resources/assets/vendor/intl-tel-input-29.5.10/`, driven by `resources/assets/kd-phone.js`, and enqueued by one block in `app/setup.php` (priority 101). `actions.js` is unchanged. The country comes from our own `/cdn-cgi/trace` (`loc=`, sessionStorage `kd_iti_country`). The POST carries E.164, and impossible numbers are blocked.
  - Library v29 facts: `initialCountryLookup` replaces `geoIpLookup`/"auto"; `isValidNumber()` is libphonenumber's possible check; country names come from `Intl.DisplayNames`; locale files are ES modules (loaded with `import()`).
  - The library defaults `separateDialCode` and `strictMode` broke typed "+44…" and "0044…" here, so both are off.
  - The modals stop click propagation, so document-level delegated click handlers never see clicks inside them; use a capture listener.
  - In the Phone state `.if-messenger` is a flex row.
  - Existing bug: `actions.js` blanks `im_type` when the type list is reopened without a choice.
  - **WP Rocket's minified JS copies (`cache/min/1/…`) are made once and never refreshed when the source changes:** dev's cached pages still load the 2026-10-29 `actions.js`. Clear all of WP Rocket's cache after any theme JS change (dev and, after the deploy, www). `claude` cannot write WP Rocket's cache dirs.
  - `wp eval` is refused by the wrapper. `leadlog_kenmore_dev` columns are id, created_at, status, sp_contact_id, sp_error, ip, country, user_agent, payload (readable with `wp dev db query`).
  - TEST: leadlog 47–51, SendPulse 44522290/318/428/432/435. Ops `wordpress/intl-tel/`.
- **2026-11-04 afternoon (dev only):**
  - Calendly fixes 5 ("Loading calendar…" cover) and 4 (direct iframe on /demo/) were reverted at Alex's request. /demo/ (1733) and its 11 translations are back on the Phase 3 widget.js embed; fix 3 (popup warm-up) stays. The 11 jobs (377016–377026) ran on codex-lb in about 3 minutes, so the queue is much faster than the 2026-10-23 rate of about one job per 5-minute tick.
  - The theme's `main.css` raises every `.form-field .input-field` placeholder from opacity .3 to 1 on `:focus`, so an example number reads like a typed value. The phone field overrides this (`.kd-iti input[name=im]:focus::placeholder{opacity:.3}`, inline CSS in the setup.php block).
  - The `im_type` bug is fixed in `actions.js`: only `.fake-select button.option[data-type]` sets it.
  - `ssh -T git@github.com` is always denied here (no key for the bare host). The notes remote goes through the `github-notes` alias with `~/.ssh/gh-notes`, a deploy key on kenmore-notes. A push denied at 11:16 UTC worked again by 14:38 with no local change.
  - Ops `wordpress/calendly/REPORT-followup.md`.
- **2026-11-04 (deploy guard):** the guard's posts line skips auto-drafts, but its terms line doesn't. When an admin opens "Add New" on live, WordPress creates an auto-draft and Polylang gives it a `language` relationship, so the third terms count (term_relationships) goes up while posts stay the same. This happened with live 19822, an auto-draft by denis (ru_RU), 2026-11-03 09:25:43, tagged `en` (tt 102); live's count went from 7455 to 7456. The same ID on dev is a different post (revision of 1733), so "carrying it over" by ID is wrong. WordPress deletes auto-drafts older than 7 days (daily `wp_scheduled_auto_draft_delete`), and the count then drops back by itself. To find such a row read-only, diff `object_id, term_taxonomy_id` between `wp site` and `wp dev` `db query`.
- **2026-11-06 (Changelog page, dev only):** page **19880** `/changelog/` published (post_title "Changelog", H1 "Kenmore CRM Changelog" in content, parent 0, `views/template.menu-api.blade.php` as Brand Guidelines 6813, language `en`) under the kt_auto guard; nothing queued, **no translations yet**. Resources pages (6813, Support Guides 6559, FAQ 7105) put the H1, eyebrow and intro in a hand-written `section.forex-crm-first-section` inside the first `wp:html` block; the template's own H1 is commented out. Their closing section is the template + ACF `pre_footer_*`/`conclusion_text`; 6813 and 6559 carry identical values (API-themed); 19880 got them first, then its own changelog copy in the same five fields the same day (ops `changelog/closing/`). Hero image slot is 465px wide, height from the image; stock heroes are transparent SVGs on a tinted hero, so the imagegen hero (attachment **19879**, `uploads/2026/11/changelog-hero.png`, 8:7) had its white background cut out (19878, the white version, deleted). **Resources mega panel = Custom HTML widgets `custom_html-6` (left) / `custom_html-7` (right)** on Main Menu item 13956, same mechanism as Forex/Prop; their icons are 1.8-stroke outline SVGs whose Active file is the same drawing in #fa6c06. Brand Guidelines' entry at the top of `custom_html-7` was replaced in place by Changelog (icons 19882/19883 `2026/11/Changelog{Default,Active}.svg`; SVG upload needs `media import --user=admin`, svg-support refuses it otherwise); 6813 untouched and still in the sitemap. Label "Changelog" stays English in other languages until it is added to Theme strings. WP Rocket on dev now holds cached pages (`cache/wp-rocket/dev.kenmoredesign.com/`), so widget changes need a purge-all. Ops `wordpress/changelog/` (HOWTO-add-release.md, menu/ROLLBACK.md).
- **2026-11-06 (dev only, phone field in RTL):**
  - The theme's `main.css` places `.fake-select` (the Phone or Messenger control) with physical sides: chevron `right`, icon `margin-right`, list `left:0`, a 4px `margin-right` gap. The site's RTL fixes live in Additional CSS (custom_css post 2166, `wp-custom-css`), which now mirrors these under `[dir="rtl"]`. Saving 2166 queues no translations (kenmore-translate handles only post and page).
  - `kd-phone.js` now carries the blocking message in all 12 languages, the label gets the message language's own `dir` (ku is rtl although Polylang marks it ltr), and the number input gets `dir="ltr"` while the phone field is on.
  - On www, WP Rocket's minified files are `cache/min/1/<source path>?ver=<the min file's mtime>`, and Cloudflare caches them for 10 years by URL. A WP Rocket clear therefore needs no Cloudflare purge; www HTML is `cf-cache-status: DYNAMIC`.
  - Ops `wordpress/intl-tel/rtl/`.
- **2026-11-06 (Changelog translated, dev):** 19880 has 9 translations, slug `changelog`: fr 19885, ru 19887, tr 19888, zh 19889, fa 19892, he 19893, es 19894, ko 19895, ar 19897 (group term 666). **ja and ku failed**: codex-lb timed out (`cURL error 28`, 120 s, 0 bytes) twice for each, while the other nine passed. kenmore-translate logs the error and still marks the action `complete`, so a `complete` status doesn't prove a translation was written. **Don't run a page's 11 `kt_translate_post` jobs with one CLI `action run`**: WP-cron's queue runner claimed 4 of them at the same time, and the concurrent jobs overwrote each other's Polylang map (`post_translations` description). es/ko/ar were created and tagged with the group but left out of the map. Those three were deleted and re-run one job at a time (ops `changelog/tools/translate.sh` waits for each job). New translations got suffixed slugs (`changelog-2`…); `kt_fix_slugs_batch [[19880]]` renamed exactly those 9. The wrapper refuses `wp eval`, and `action-scheduler action create` has no `--porcelain`. Theme string "Changelog" was added (values = each translation's post_title, locked), so the Resources label is translated in those 9 languages and links to `/<lang>/changelog/`; ja/ku still show English. `_kt_source_hash` = md5(post_title|post_content|post_excerpt) (kenmore-translate.php:415), confirmed against a stored hash.
- **2026-11-11 (dev only, Forex CRM platform strip):** `/forex-solutions/forex-crm/` (421) got an H2 + paragraph + the home logo row between `.forex-crm-above-the-fold-section` and `.crm-features-section`. It lives in `template-forex-crm.blade.php` (block `kd:platforms-strip`, printed only when `get_the_ID() === 421`), not in content: 421's post_content is empty and its ACF wysiwyg `editor` runs wpautop, which wraps a `<picture>` in `<p>`. That template also serves the 11 Forex CRM translations and all 12 Prop Firm CRM pages (5115/12776/10663–10669/17250/17863/17864). The row loops home 1830's `partners` gallery (attachments 191–194, all with empty `_wp_attachment_image_alt`) with the partial's markup and inline style, plus alt text. Custom CSS (2166) already gives `.partners-section` `padding-bottom:80px` everywhere. Template md5 dev 1c61cf48… (was 632893b0…); **www needs the deploy to carry it**. No post was saved, nothing queued. Ops `wordpress/forex-crm-platforms/`.
- **2026-11-11 19:33 UTC (dev, temporary): robots.txt opened for a crawler.** dev has a **physical** `/var/www/html/kdsites/dev/robots.txt` (not WordPress's virtual one): the vhost's `location = /robots.txt` serves it statically. Original: 28 bytes `\n\nUser-agent: *\nDisallow: /\n`, 2026-04-28, sha256 2978169a…, backup in this repo `hosts/backups/dev-robots-2026-11-11/` and on kd-site `~/dev-robots/robots.txt.bak-2026-11-11`. Now `User-agent: *\nAllow: /\n`, written in place as claude (the webroot dir is `drwxr-sr-x`, so claude can't create or delete files there but can rewrite the group-writable file; owner and mode unchanged). No backup beside the file: that needs root, and `robots.txt.bak-<date>` would be served (nginx's deny regex needs a name *ending* in `.bak`). `blog_public` stays 0, and the homepage still serves `noindex, nofollow`. Cloudflare caches `/robots.txt` for 8 days (`max-age=691200`, HIT), so the change and the revert each need a purge of that URL; there is no Cloudflare token on Ops or kd-site. Revert: kd-site `~/bin/dev-robots-revert.sh` (source ops `kdsites/dev-robots-revert.sh`; restores the backup in place, checks sha256, idempotent, purges only if `CF_API_TOKEN`/`CF_ZONE_ID` are set, logs `~/dev-robots/revert.log`). Auto-revert is **at job 1, 2026-11-12 01:33 UTC**; `at` was used because claude's user systemd has `Linger=no`, so a `systemd-run --user` timer would die at logout. The deploy keeps www's own robots.txt (`PRESERVE` in deploy-dev-to-live.sh), so this can't reach www. Manual revert: `ssh kd-site '~/bin/dev-robots-revert.sh && atrm 1'`.
- **2026-11-11 21:52 UTC: dev robots.txt reverted** by hand (`~/bin/dev-robots-revert.sh`, then `atrm 1`; atq empty). File back to the original (sha256 2978169a…, `Disallow: /`, owner and mode unchanged); Cloudflare served `Disallow: /` straight after (HIT), so no purge was needed. `blog_public` still 0; homepage still `noindex, nofollow`. The kd-site backup `~/dev-robots/` and the revert script stay in place; the window it was open is over.
- **2026-11-11 23:05 UTC (dev only): "Best Forex CRM Providers 2026–2027"** published on dev as **page 19999** `/best-forex-crm-providers/` (page, not post: dev permalinks carry dates and there is no custom-permalink plugin) with methodology child **page 20000** `/best-forex-crm-providers/methodology/`, attachments 19994–19998, all under the kt_auto guard (nothing queued, no translations). Template facts, the deploy search-replace caveat (`dev&#46;`), the imagegen parallel-run race and undo: `kd-site-best-forex-crm-2026-11-11.md`; job folder ops `wordpress/best-forex-crm/`.
- **2026-11-11 23:50–23:58 UTC (dev only): /blog/ (page 23) "Featured Posts" is a Getwid Recent Posts block (newest 100 posts, sticky ignored), not a featuring mechanism.** A static card for page 19999 now leads the grid (page 23 content, guarded; revert script in ops `wordpress/best-forex-crm/blog-featured/`). Featured images of 19919/19918/19917 replaced (19922/19921/19920 → 20007/20008/20009); translations keep the old ones. Details: `kd-site-best-forex-crm-2026-11-11.md`.
- **2026-11-12 16:20–16:50 UTC (dev only): the article is now blog post 20045** `/2026/11/12/best-forex-crm-providers/`; pages 19999/20000 trashed; old URL 301s via WordPress core's slug guess (no redirect rule: the Redirection plugin can only be driven from wp-admin), `/methodology/` 404s. /blog/ static card removed from page 23 and fr 11146. Details: `kd-site-best-forex-crm-2026-11-11.md`; job folder ops `wordpress/best-forex-crm/blog-post/`.
- **2026-11-12 (dev only, TradeLocker logo):** Home and Forex CRM share **one** logo list: home 1830's ACF gallery `partners` (the Forex CRM block reads `get_field('partners', 1830)`); the 11 home translations each keep their own copy. TradeLocker added as attachment **20044** (`uploads/2026/11/tradelocker.svg`, alt "TradeLocker", traced from Alex's PNG); gallery now `191,192,193,20044,194` (MT4, MT5, cTrader, TradeLocker, xOpenHub). DXtrade and Match-Trader have no logo anywhere, text only. The `kd:platforms-strip` block in `template-forex-crm.blade.php` now prints on **421 and 5115** (Prop Firm CRM, same spot: after `.forex-crm-above-the-fold-section`); its sentence lists TradeLocker. Both strip `<style>`s gained a 5-logo phone rule (3+2 centred below 576px, via `:has()`; other counts keep 2×2); `partials/partners.blade.php` now prints the attachment's alt (191-194 have none). Desktop: 5 logos at natural size fit the 1000px row with 57px gaps. dev md5: template `9a92d086…`, partial `4277d04c…`; **www's deploy must carry both**. Uploading SVG via `media import --user=admin` works (svg-support active; it rewrites the XML). The wrapper has no WP Rocket command (`rocket` is not registered), so the page cache was left for Alex to purge. Ops `wordpress/tradelocker-logo/`.
- **2026-11-13 18:55–19:16 UTC (dev only): prop copy matches the forex facts.** Alex confirmed prop = forex: free setup, fixed monthly service fee from USD 1,500/month set per proposal and not tied to usage, 24/7 human support, an assigned dedicated project manager; prop FAQ platform list MT4, MT5, cTrader, TradeLocker, DXtrade, Match-Trader and xOpenHub. 22 exact replacements on 8 pages: post_content of 6698 pricing-billing, 6585 general-questions, 4031 fixed-cost, 6642 /prop-firm-faqs/, 6643 technology-integrations, 6741 migration, 6777 trader-dashboard (FAQ answers appear twice: visible + in-content FAQPage JSON-LD), plus meta 4268 `kinds_4_4_description` (the /prop-firm-solutions/ hub's card text lives in ACF; post_content is empty) and 6643 `conclusion_text`, `pre_footer_description`, `_yoast_wpseo_metadesc`. Saved as alex under the kt_auto guard, 0 kt jobs queued; translations in 11 languages deliberately left unchanged. Before-copies on kd-site `~/prop-copy-update/before/`, tools and exact old → new in ops `wordpress/prop-copy-update/` and `handoff/prop-copy-update.md` (for the www rollout by hand). Same day: agent-guide.md v1.3 (ops a0267c4) installed on dev with install-dev.sh.
- **2026-11-13 19:18–19:34 UTC (dev, temporary): robots.txt opened again for a Kenmore-only re-crawl from spark.** Same method as 2026-11-11: original backed up to kd-site `~/dev-robots/robots.txt.bak-2026-11-13` (sha256 2978169a…, identical to the 11-11 backup), file rewritten in place to `Allow: /`, safety revert as `at` job 2 (+3 h). Cloudflare served `Allow` straight away (cf-cache-status EXPIRED → fresh), so no purge was needed. Restored at 19:34 with `~/bin/dev-robots-revert.sh` + `atrm 2`: sha256 matches, owner www-data and mode 775 unchanged, atq empty, Cloudflare serves `Disallow: /` (HIT). Two crawls ran in the window (the first, before agent-guide v1.3, is kept on spark as `crawl-kenmore-dev-2026-11-13-superseded/`).
- **2026-11-13 19:52 UTC (dev only): "Best Prop Firm CRM Providers 2026–2027" published as blog post 20069** `/2026/11/13/best-prop-firm-crm-providers/` (alex, All About Forex, en; hero 20070, vendor screenshots 20071–20080), same format, CSS and image style as forex post 20045. Data: spark `~/competitors/prop/` after the Kenmore re-read from the 13 Nov dev crawl: Kenmore 98.00 (93.00 site-only), FXCRM 92.00, Intivion 87.50, FxTrusts 87.25, TradeCore 83.08, YourPropFirm 81.75, FXPropTech 80.25, PropForge 76.75, ZenPropTech 76.00, Execurve 75.62. Saved under the kt_auto guard (no translations). Job folder ops `wordpress/best-prop-firm-crm/` (README has rebuild and undo). Files reach kd-site through the Herdr kdsite terminal (base64 heredocs, chunked under the 128 KB argument limit); a tailnet HTTP server for transfers was refused by the auto-mode classifier. Known leftover: forex post 20045 still lists Kenmore's prop onboarding fee as a limitation.
- **2026-11-13 21:45 UTC (dev only): post 20069 hero replaced** on Alex's request (v1 looked nearly the same as the forex hero). New attachment 20082 `bpf-prop-firm-crm-funding-path-hero.jpg` (same palette and flat style, new layout: peach and pale-blue circles, a 3-step staircase, one dashboard card, a coin stack) is now in the body, the featured image, og:image and the /blog/ card. Old hero 20070 is still in the media library (not deleted). Saved under the kt_auto guard, 0 translations queued; the post date is unchanged.
- **2026-11-16 (dev only): Forex CRM / Prop Firm CRM dashed line is self-fitting.** The theme's line is one fixed `img/forex-crm/forex-crm-line.svg` (1191×3492) as the `::before` of the first `.crm-feature-card .card-content` (main.css). It was drawn for 7 cards, so on the 8-card pages 421 and 5115 it missed the badges by 15→259px (Forex) and 15→419px (Prop), crossed text and images, and never reached card 8. The platforms strip did not cause it: the drift was the same as measured on 2026-10-28. Fix in `views/template-forex-crm.blade.php` (block `kd:selffit-line`; serves 421, 5115 and their 22 translations only): it hides the theme line, draws one masked copy of the same path per badge gap, and a script picks per gap the least-distorted stretch from a 176-entry pool with no text/image crossing (8px clearance, else 4px) within ±120px of the container, then fits it badge to badge. Shown from 1240px only if every gap fits. Verified 120/120 (12 languages × 2 pages × 1240–1920). md5 `9a92d086…` → `da73338b…`; backup kd-site `~/prelaunch-check-backup/`. Job: ops `wordpress/prelaunch-check/`.
- **2026-11-16: kenmore-translate audit facts.** (1) The trading-platforms block (`kd:platforms-strip`) prints only on English 421/5115: no translated CRM page has it, and the plugin can't translate it without a full Theme-strings run (`do_translate_strings` re-translates the whole list per language). (2) Changelog 19880 ja/ku: codex-lb times out at 120s with 0 bytes on every attempt (2 on 11-06, 2 on 11-16); the other 9 languages and other pages work. (3) 6643 (prop FAQ Technology & Integrations): the English FAQPage JSON-LD is invalid (line 51, col 287), so all translations inherit it. (4) Someone else ran 20069 ×11 (12:49–13:41) and 20045 ×11 (13:46–14:38) on 11-16; 20045's suffixed slugs are now shared again. (5) Re-translated this session: prop FAQ 6642/6585/6643/6698/6741/6777, 4031 and 4268 ×11, 5115 fr es ru tr zh ko ku. Before-copies kd-site `~/prelaunch-check-backup/before/`.
- **2026-11-16 21:20 UTC (dev only): trading-platforms block now on the 22 translated Forex/Prop Firm CRM pages** (Alex's decision). `template-forex-crm.blade.php` prints `kd:platforms-strip` when `pll_get_post(ID,'en')` is 421 or 5115 (md5 `550472e0…`). Heading and sentence are translated only through kenmore-translate Theme strings. A run can be limited to chosen strings: `do_translate_strings` translates only the entries in `kt_theme_strings`, and the front end reads only `kt_string_i18n` (longest source first). So swap the list to just the new strings, queue `kt_translate_strings ["<lang>"]` one at a time, and restore the list (+new) in an EXIT trap. Done with ops `wordpress/prelaunch-check/tools/strings-run.sh`: 129 → 131 entries, map 145 → 147 keys, 0 existing keys changed. `kt_theme_strings` is stored with CRLF separators (admin textarea); write it back via stdin to keep the bytes. The deploy must carry `kt_theme_strings` and `kt_string_i18n` or www's translations show the block in English.
- **2026-11-16 20:00 UTC (dev): 6643 FAQPage JSON-LD fixed** (an `<a href="…">` inside a JSON string; now `href='…'`, no visible change) and re-translated ×11; valid in all 12 languages. Site-wide: kenmore-translate masks `<script>`, so FAQ JSON-LD stays English on every translated FAQ page.
- **2026-11-24:** dev page 28 "Mobile Solutions" (`/forex-solutions/mobile-solutions/`, template `views/template-mobile-solutions.blade.php`, child of 10 `forex-solutions`) was private (404 logged out, no redirect rule). Set to publish at the user's request, with `kt_auto` 0 during the save so no translation jobs were queued (it has no translations or `_kt_source_hash`). Dev only.
- **2026-11-24 (dev only): Forex Broker Mobile App page 20266** `/forex-solutions/forex-mobile-app/` published (parent 10, `views/template.menu.hero.blade.php`, language `en`, featured image 20267, English only: saved under the kt_auto guard, no `_kt_source_hash`, so the first unguarded publish save queues 11 languages). One `wp:html` block; CSS/JS/images are plain files in `wp-content/uploads/forex-mobile-app/` (`kma.css`, `kma.js`, `img/*.webp`, versioned `?v=N`, not in the media library, so Robin never resizes them), built from ops `wordpress/forex-mobile-app/` (`src/body.html` + `tools/build.py`; undo list in its `CHANGES.md`). Class prefix `kma-`, motion by `data-kma-motion="a|b|c"`; meant to be reused for the prop version (`/prop-firm-solutions/prop-firm-mobile-app/`, not built, linked from the page and 404 until then). Page 28 Mobile Solutions is private again. Menus: Navigation (term 4) item 20269 "Mobile App" after Payment Solutions (icons 410/398); mega widget `custom_html-2` gained "Mobile App", `custom_html-3` an invisible spacer row to keep the separators level. APK at `uploads/app/kenmore-mobile-demo.apk` (5518594 bytes), served as `application/octet-stream` until nginx gets an `.apk` type on dev and www (snippet in CHANGES.md); the deploy carries the file. Test leads to delete: leadlog 58/59, SendPulse 45062714 and 45063537.
- **2026-11-24: facts learned on that job.** (1) Theme `div.wrapper#top` is `overflow:hidden` (main.css), which disables `position:sticky` anywhere in page content; a page-scoped `.wrapper:has(.x){overflow:visible;overflow-x:clip}` fixes it (the Customizer CSS does the same for pages 3391/3531). (2) `template.menu.hero` prints the Forex icon row (menu "Navigation", icons from ACF `icon`/`icon_h` on the menu item), then post_content, then the same ACF closing CTA as the No Menu template; its own hero block only prints when ACF `subtitle` is set. (3) Tagging a lead without theme edits: PHP keeps the last `message` field, so a hidden `input[name=message]` appended after the textarea reaches leadlog, SendPulse and the Calendly prefill; the email subject is fixed. `#contacts-modal2` is unused on Forex pages and can be re-skinned by page JS. (4) The theme's `showModal()` copies every `[data-src]` to `src` when any popup opens: use another attribute name for deferred images. (5) WP Rocket on dev: `exclude_css`/`exclude_js` now hold `/wp-content/uploads/forex-mobile-app/(.*)`; without that, minified copies of page assets go stale and `?v=` is dropped. Its `lazyload` rewrites content `<img>` unless `data-no-lazy="1"`. (6) nginx `mime.types` has no `apk`; `kenmore-deny.conf` does not block `.apk`. (7) agent-run sandbox: no `imagegen` (sudo blocked by no-new-privileges) and no browser; the orchestrator runs both. Two `imagegen generate` calls started in parallel returned each other's images under the wrong `--out` names: run them one at a time.

### 2026-11-25: Prop Firm Mobile App page (dev)

- Page 20276 `/prop-firm-solutions/prop-firm-mobile-app/` (parent 4268, `template.menu.hero`), featured image 20277.
  Built from ops `wordpress/prop-firm-mobile-app/` (CHANGES.md there). It loads the forex page's
  `uploads/forex-mobile-app/kma.css` and `kma.js` (`?v=5`); its images are in `uploads/prop-firm-mobile-app/img/`.
  Deleting the Phase 1 assets breaks this page too.
- `template.menu.hero` prints menu "Prop Firm Navigation" (term 71, walker3) when the body has
  `parent-pageid-4268` (or 6846/7283); otherwise "Navigation" (term 4). Prop mega panel = Main Menu item 4272,
  widgets `custom_html-4` (left) and `custom_html-5` (right).
- 5118 Prop Firm Dashboard (`template-traders-room`) and 5115 Prop Firm CRM (`template-forex-crm`) are ACF-driven
  and do not print post_content.
- Menu entry "Mobile App" for the prop side: added 2026-11-25 (later the same day, after Al asked for it): item 20281
  in menu 71 at position 5, plus widgets `custom_html-4`/`-5`. 12 items fit the icon row in one line at >=1200 px;
  below that the row scrolls sideways, as it did with 11.
- 2026-11-25 round "owner-facing rewrite" on both mobile app pages: shared `uploads/forex-mobile-app/kma.css`/`kma.js`
  are at `?v=7` (benefit cards, ecosystem diagram, hybrid card, art beside every phone); both pages load them.
- Hub promo cards (2026-11-25): `/forex-solutions/` (page 10) keeps cards in ACF repeater `kinds`, printed as
  `#item-N`; the AI Agents card is row 4 with a scoped `<style>` in its description that sets flex `order`. The
  Mobile App card was appended as row 5 with `order:0`, so no id shifted. `/prop-firm-solutions/` (4268,
  `template-solutions`): wide cards are repeater `kinds_1`, printed as `#item2-N`; AI card row 0, Mobile App row 1,
  ordered by flex `order` on `#cards > .container`. To add a card above another, append a row and reorder with CSS;
  do not insert, the scoped CSS targets the ids.
- 2026-11-25 (root window): nginx `location ~* \.apk$` (type `application/vnd.android.package-archive`, attachment)
  added before the static-assets location in `sites-available/dev` and `000-default` (www server block); backups
  `/root/nginx-bak-{dev,000-default}-20261125-143216`. Cloudflare still caches the bare APK URL as octet-stream, so
  both pages link `kenmore-mobile-demo.apk?v=2`.
- 2026-11-25: "Prop Firm API" (item 5489) removed from menu 71 (prop icon row) at Al's request: 12 items made the
  labels wrap to three lines. Re-create commands in ops `wordpress/prop-firm-mobile-app/CHANGES.md`. Shared
  `kma.css`/`kma.js` are at `?v=9`.
- 2026-11-25 (later): phone layout of the `.kma-eco` diagram rebuilt (two client nodes, CRM, a spine with full-width
  service rows; desktop SVG animation unchanged). RTL fixes for ar/fa/he in the shared files: `.kma-screen`/`.kma-dots`
  forced `direction:ltr` (pattern B's track slid out of the phone), eco curves assigned by on-screen order, and
  `html[dir="rtl"]` overrides because the theme's `[dir="rtl"] .wrap-content ul li{padding-right:1.8em}` reaches into
  list-based cards. Shared `kma.css`/`kma.js` were at `?v=12` after this (now v13, below). Cloudflare caches them for 10 years per URL, so a fix
  reaches a page only through a new `?v=`, and translated pages only after their translation jobs are re-run.
- **kenmore-translate skips any block that contains `application/ld+json`** (`is_protected_block()`), reports success
  and sets the hash. A page stored as one `wp:html` block with its FAQPage JSON-LD inside comes out with a translated
  title and an English body. 20266 and 20276 are therefore two `wp:html` blocks: body, then JSON-LD only (the JSON-LD
  stays English on translations, as on other FAQ pages).
- 2026-11-25 translations (plugin, 11 languages each): 20266 → fr 20293, es 20320, ru 20322, tr 20324, zh 20326,
  ko 20328, ja 20329, ku 20332, ar 20333, fa 20335, he 20337; 20276 → 20349…20359 in the same order; hubs 10 and 4268
  and blog posts 20045/20069 updated in place (the hub ACF repeater rows carry over with the job). Menu label
  "Mobile App" added to `kt_theme_strings` and translated as one string (`kt_string_i18n` 147 → 148 keys); method and
  log in ops `wordpress/mobile-app-translations/`. A guarded save can still queue jobs if the guard is not in place:
  check pending jobs after every save while a run is going.
- Translated prop pages used to show the **forex** icon row (the views test `parent-pageid-4268`/`page-id-4268`, and
  translated hubs have other IDs; www still does this until the next deploy). Fixed on dev 2026-11-25 in the theme:
  `sage/app/filters.php` has a `body_class` filter that adds the English counterpart's `page-id-4268` /
  `parent-pageid-{4268,6846,7283}` class on translated pages and a `nav_menu_css_class` filter for the current item;
  `app/walker.php:130` compares with the English ID. Backups and undo: ops `wordpress/prop-firm-mobile-app/`
  (`backup/theme-f5/`, CHANGES.md "Fixes 5"). After the deploy, purge WP Rocket for translated prop paths on www.
  That part went to www with the deploy of 2026-11-25 (checked in a browser). Correction: the current-item filter is
  `wp_nav_menu_objects`, not `nav_menu_css_class`.
- Forex icon row (menu 4 "Navigation", walker `magomra_walker_nav_menu2`, which also prints the API and Partners
  rows): translated forex pages marked no current item, and translated forex hubs linked to subpages instead of the
  hub anchors. Fixed **on dev only** 2026-11-25 after that deploy (www still has it until the next one): the
  `wp_nav_menu_objects` filter in `sage/app/filters.php` also runs for walker2 + menu term 4, and
  `app/walker.php:68` compares hub ID 10 with the English ID. Backups and undo: ops
  `wordpress/icon-row-current-forex/`. After the next deploy, purge WP Rocket for `/<lang>/forex-solutions/` on www.
  Still open (old): translated children of `forex-api-for-developers` (821) print the forex row instead of the API
  row (`parent-pageid-821` missing on translations), and translated 821 marks no current item in the API row.
- **2026-11-26 (dev and www, at the user's explicit request):** old page 28 `/forex-solutions/mobile-solutions/`
  (private on both) now 301s to `/forex-solutions/forex-mobile-app/`. The "Redirect Redirection" plugin
  (`redirect-redirection`) has no CLI but its rules are plain rows: `wp_irrp_redirections` (from, match, to, status,
  timestamp, type `redirection`; relative paths) plus 16 `wp_irrp_redirectionmeta` rows per rule (copy from an
  existing rule). A rule added with `wp <site> db query` works at once, no cache to clear. New rule id 37 on both;
  undo in ops `wordpress/forex-mobile-app/CHANGES.md`. Rule 16 `/solutions/mobile-solutions/` was retargeted to the new page too (was
  `/forex-solutions/`). This corrects the 2026-11-12 line saying the plugin can only be driven from wp-admin.
- kma v13 (2026-11-25): `.wrapper:has(.kma){overflow-y:clip}`; v5's `overflow:visible` (needed for sticky pinning) let
  the theme's footer leaf (`.footer:after`, `bottom:-100px` under 992 px) add a 100 px white band on phones. v12 → v13
  reached 20276 and the 22 translations by a DB-level `search-replace` of the two asset URLs, not by translation jobs,
  so `_kt_source_hash` of 20266 and 20276 is stale: the next unguarded save of either queues 11 jobs.
- `claude` cannot delete WP Rocket cache files (www-data, 2755) and the wp wrapper has no `rocket` command; a no-op
  `post update <ID> --post_status=publish` (under the kt_auto guard for English posts) clears that post's cache.
- 2026-11-25 blog posts: 20045 (best forex CRM) Kenmore Design mobile cell "iOS, Android", score 91.88 → 96.88, dated
  update sentence, two source links; the local build sources in ops `wordpress/best-forex-crm/` still say 91.88, so a
  rebuild would revert it. 20069 (best prop firm CRM): "93.00 on site statements alone"/"Kenmore-confirmed" wording
  removed, 98.00 kept, sources added. Links in posts are stored as dev URLs. Agent guide v1.4 (mobile app pages) is
  installed on dev (ops commit d7ba1bc).
- Naming (Al, 2026-11-25): the forex client area is always "Trader's Room"; the prop one is the Prop (Firm) Dashboard.
- Theme gotcha: `.tick-list,.tpg ul { align-items:flex-start }` stops grid children stretching; and `.tpg ul li { align-items:center }` reaches into custom list-based cards inside page content.
- YourProp demo captures: the capture agent's "full-length" stitch can silently fall back to one screen
  (2205 px). Ask it to report pixel heights.

### 2026-11-26: SEO review job (ops `wordpress/seo-2026-11/`), Phase 0

- **Drift check dev vs www, 13:52 UTC: dev is not behind.** Identical: core 7.0.9, every post row (4,326, hashed
  title|content|excerpt|parent|menu_order with dev.→www.), postmeta (499,615 rows, edit locks left out), terms (498),
  uploads (5,350 files by size), plugin versions (29), `wp-content/{themes,plugins,mu-plugins}` (17,304 files by md5)
  except `sage/app/filters.php` and `sage/app/walker.php` (dev ahead: the forex icon-row fix of 2026-11-25).
  Expected per-site differences only: `broken-link-checker` active on www, inactive on dev; options `blog_public`
  (dev 0), `auhfc_settings_sitewide` (www 1361 bytes with GTM, dev 250: **dev loads no GTM, so no GA4/PostHog/Clarity
  tags run on dev**), `wp_rocket_settings`, `acf_pro_license*`, cron, `kd_calendly_webhook_log` (www only). Webroot:
  dev has `.cache/`, a 4343-byte `.htaccess` (www 199; nginx ignores both) and the 28-byte `robots.txt` (www 436).
  Method (repeatable, read-only): the queries and file lists are in ops `wordpress/seo-2026-11/README.md`.
- **dev before the lock (13:50 UTC):** indexing was held off by three things, all outside nginx: the physical
  `robots.txt` (`Disallow: /`, writable by claude), `blog_public` 0 (meta robots `noindex, nofollow`, in the database)
  and Yoast's `X-Robots-Tag: noindex, follow` on sitemaps. No `X-Robots-Tag` on pages, static files, `llms.txt` or
  errors. Cloudflare caches `/robots.txt` (cf-cache-status HIT, max-age 691200).
- **Staged, not run (needs a root window):** `phase0/dev-seo-lock.sh` (nginx: `X-Robots-Tag "noindex, nofollow"
  always` on every response of the dev vhost, PHP's own header hidden, `/robots.txt` answered by nginx with
  `Disallow: /`) and `phase0/dev-full-backup.sh` (zip of the dev tree + `wp db export`, to
  `/var/backups/kenmore-ops/kdsites/seo-2026-11/`). Both are fed over ssh (`ssh root@kd-site 'bash -s -- --run' <
  script`), dry run without `--run`.
- **2026-11-26 14:25–14:27 UTC (root window): full dev backup taken** with `dev-full-backup.sh --run`:
  `/var/backups/kenmore-ops/kdsites/seo-2026-11/dev-full-before-2026-11-26_142524.zip` (2,707,473,010 bytes, 35,722
  entries, root 600, `unzip -t` passed, sha256 9774a680…feaf4811 in the `.sha256` beside it; log line in
  `backups.log` there). It holds the dev tree without `*/cache/*` plus the dump `dev-seo-before-2026-11-26_142524.sql`
  (316 MB). dev stayed up. Free space after: about 11 GB. Restore (root, dev in maintenance mode first):
  `unzip -p <zip> dev-seo-before-2026-11-26_142524.sql | sudo -u www-data wp --path=/var/www/html/kdsites/dev db import - --default-character-set=utf8mb4`,
  then `unzip -o -q <zip> -x dev-seo-before-2026-11-26_142524.sql -d /var/www/html/kdsites/dev`.
- **2026-11-26 14:38 UTC (root window): dev is locked in nginx, permanently.** `dev-seo-lock.sh --run` rewrote
  `/etc/nginx/sites-available/dev` (sha256 c9e10f7e… → 1067b8e0…; backup `/root/nginx-bak-dev-20261126-143804`),
  `nginx -t` ok, reloaded. Now: `add_header X-Robots-Tag "noindex, nofollow" always;` at server level in the 443
  block, repeated in `location = /robots.txt`, in the `.apk` location (locations with their own `add_header` do not
  inherit) and in the port-80 block; `fastcgi_hide_header X-Robots-Tag;` in both PHP locations (Yoast's sitemap
  header no longer doubles it); `/robots.txt` is `return 200 "User-agent: *\nDisallow: /\n"` from nginx, so **the
  webroot `robots.txt` is no longer read**: the 11-11/11-13 way of opening dev for a crawler (editing that file) no
  longer works, and `~/bin/dev-robots-revert.sh` is obsolete. Checked at the origin (15 URLs incl. 403/404, one
  header each, port 80 too) and through Cloudflare. Static files Cloudflare cached before 14:38 keep their old
  headers until they expire or dev is purged. Lighthouse's SEO "is crawlable" check will always fail on dev: expected.
  Any new `location` with its own `add_header` in this vhost must repeat the X-Robots-Tag line.
  Undo: `ssh root@kd-site 'cat /root/nginx-bak-dev-20261126-143804 > /etc/nginx/sites-available/dev && nginx -t && systemctl reload nginx'`.
  The deploy script named in Alex's "make sure not to run that script" was `deploy-dev-to-live.sh`; it was only read, never run.

### 2026-11-26: SEO audit of www finished (read-only), facts worth keeping

Report: ops `wordpress/seo-2026-11/audit/out/AUDIT.md`; plan waiting for Alex: `wordpress/seo-2026-11/PLAN.md`.
Nothing was changed on www or dev by the audit.

- **WP Rocket page cache is only served with the `pll_language` cookie** (or a user agent containing `Google`,
  `Chrome-Lighthouse`, `WP Rocket/Preload`), on www and dev alike. `wp-content/wp-rocket-config/<host>.php` line 93:
  `$rocket_cache_mandatory_cookies = 'pll_language';`. WP Rocket adds it itself while Polylang's "Detect browser
  language" (`polylang` option, `browser`) is on (`wp-rocket/inc/3rd-party/plugins/i18n/polylang.php`), and rewrites the
  config when that option changes. First visits, Bing and AI crawlers therefore get uncached PHP without minify, defer
  or lazy loading (first byte 0.59 s against 0.13 s; translations 1.15 s). PageSpeed tests the cached variant.
- **Cached pages freeze lead-form values.** `sage/app/setup.php:80` prints `country` (from `HTTP_CF_IPCOUNTRY`),
  `firstPage`, `refSite` into the page and `:136-151` sets the `firstPage`/`refSite` cookies in PHP; `actions.js`
  sends them with each lead to admin-ajax. The cached www home page carried `"country":"DE"` on 2026-11-26.
- **`robots.txt` on www is a plain file in the webroot** (dated 2026-11-07) and is in the deploy's PRESERVE list, as are
  `.htaccess` and `wp-content/advanced-cache.php`; `wp-content/wp-rocket-config/` is not synced either. A robots.txt or
  WP Rocket config change never reaches www through a deploy. It disallows `/wp-content/cache/`, `/wp-includes/` and
  `/*?*`, which covers most CSS and JS of the cached page.
- **CRM pages:** the inline `kd:selffit-line` script in `sage/resources/views/template-forex-crm.blade.php:165-304`
  blocks desktop browsers (≥1240 px) for 3.7 to 4.1 s on load (`samples()`, 3,756 `getPointAtLength` calls).
- **Side effects of the audit on www:** one WP Rocket cache file written for `/fr/forex-solutions/forex-crm/`, about
  100 anonymous visitor records in Chatwoot from browser loads, one home-page load with analytics beacons allowed.
- kd-site disk on 2026-11-26: 11 GB free of 75 GB (86%); a full dev backup is 2.7 GB.

### 2026-11-26 19:40–22:00 UTC: SEO build on dev (approved by Alex; dev only, nothing on www)

Plan: ops `wordpress/seo-2026-11/PLAN.md`. Built by five sandboxed sessions; each kept a replay log with before/after
copies of every file: ops `wordpress/seo-2026-11/build/<name>/CHANGES.md`, `backup/` (before) and `after/` (final, the
replay source). Full dev backup from before: `/var/backups/kenmore-ops/kdsites/seo-2026-11/dev-full-before-2026-11-26_142524.zip`.
Alex decided: one build on dev, one rollout to www later; the Forex CRM title/H1 change (plan item 8) is a later round.

| What | Files and settings on dev | Log |
|---|---|---|
| Stubs + include | `sage/resources/functions.php` line 62 lists `'seo-schema', 'consent', 'blog'`; three new files in `sage/app/` | `build/orchestrator/CHANGES.md` |
| Cached page for every visitor | `polylang` option `browser` 0 (was true); `sage/app/setup.php` (no per-visitor values printed, no PHP `setcookie`, theme CSS/JS versioned by file time, local font CSS), `sage/app/actions.php` (`send_message` reads IP/country/city/timezone from the request, first page/referrer from cookies), `sage/resources/assets/actions.js` (sets `firstPage`/`refSite` cookies), new `resources/assets/fonts/roboto/` | `build/cache/CHANGES.md` |
| CRM page freeze + first screen | `views/template-forex-crm.blade.php` (line script rewritten), `partials/head.blade.php` (inline CSS), `assets/kenmore/js/scripts.js`, `partials/content-home.blade.php`, hero block of 11 more templates | `build/first-screen/CHANGES.md` |
| Structured data | `sage/app/seo-schema.php` (Yoast `wpseo_schema_graph` filter: one Organization/WebSite id from the default-language home URL; output buffer adds SoftwareApplication on pages 421, 5115, 19488, 19550 and translations) | `build/schema/CHANGES.md` |
| Blog index | `sage/app/blog.php`, `views/template-blog.blade.php`, `template-blog-card.blade.php`, `assets/kenmore/css/blog-index.css`; `_wp_page_template` = `views/template-blog.blade.php` on pages 23, 11146–11152, 12845, 17366, 18095, 18096; WebP card images generated on first view into `uploads/kd-blog/` | `build/blog/CHANGES.md` |
| Cookie banner | `sage/app/consent.php`, `assets/kenmore/js/consent.js`, `css/consent.css`; strings in Polylang (group "Cookie banner"); dev-only stand-ins in `auhfc_settings_sitewide` (`GTM-DEVTEST1`, chat token `DEVTEST…`) | `build/consent/CHANGES.md` |

Facts learned (durable):
- **WP Rocket never rebuilds a minified CSS/JS copy** (`wp-content/cache/min/1/<source path>`) while the copy exists; the
  `?ver=` on it is the copy's mtime. After a direct edit of a theme CSS/JS file the optimised page keeps the old code.
  There is no wp-cli command for it and the folders are www-data only. The deploy empties `wp-content/cache/`, so www
  is covered by a deploy; on dev use ops `wordpress/seo-2026-11/build/tools/purge-dev-cache` (runs WP Rocket's
  settings-save path with `wp --context=admin`: adds and removes a dummy `exclude_js`/`exclude_css` entry, then lets a
  web request rewrite the config file). Page cache only: `wp dev term update category 104 --name=Uncategorized`.
- **A WP Rocket config file written from wp-cli lacks `$rocket_cache_query_strings = array('q')`** (nginx is not
  detected in CLI). To get the web-written file: move it aside and request `/wp-admin/admin-post.php` once.
- **Polylang `browser` off needs two saves from wp-cli** (`false`, then `0`): WP Rocket's hook decides with the value
  still in memory, so the first save writes the old `pll_language` line again.
- `wp --context=admin` passes the ops `wp` wrapper and loads admin-only hooks.
- The "Head & Footer Code" option `auhfc_settings_sitewide` is kept per host by the deploy, so tag gating has to be
  theme code (it is: `consent.php` rewrites the plugin's output, found by its class namespace `Techwebux\Hfc\`).
- `/ku/` is left-to-right on this site (Kurmanji, Latin letters; Polylang locale `ckb`, rtl off).
- `/ja/forex-solutions/agentic-forex-crm/` (post 19503) prints "Array" 43 times on www and dev (failed translation of
  a field), since before this job.
- Cached pages no longer set cookies from PHP, so nothing stops Cloudflare from caching HTML later.

On www at rollout (beyond what the deploy carries): check `grep mandatory_cookies wp-content/wp-rocket-config/www.kenmoredesign.com.php`
is `''` and, if not, WP Rocket > Settings > Save Changes; clear WP Rocket including minified files; purge
`…/kenmore/js/scripts.js` at Cloudflare only if a page still loads it unversioned; check the tag manager snippet shows
`type="text/plain" data-kd-consent="tags"` in the page source; robots.txt is a separate hand step (not in dev).
Undo of the whole build on dev: restore the full backup above, or per session from `backup/` as each log describes.

### 2026-11-26 (late): Alex's review of the SEO build, decisions and follow-ups

Decisions (dev changes logged in ops `wordpress/seo-2026-11/build/orchestrator/CHANGES.md`, "first review round"):
- Header drop-in animation stays. Home slider: no slide-1 illustration on phones (≤767 px), desktop unchanged.
- Cookie banner as built (Reject / Accept only). `firstPage` and `refSite` cookies stay set before a choice.
- Company facts (Alex): Kenmore Design LLC, founded 2007-08-30, +1 617 381 4865; offices 189 The Strand, 3rd Floor, Gzira
  GZR 1024, Malta and 276 Fifth Avenue, Suite 704, New York, NY 10001 (shared space; the Google Business Profile for the
  US entity still shows an older Boston address and Alex is undecided about it). Profiles: LinkedIn
  `company/kenmore-design-llc`, X `kenmoredesign`, Facebook `successasaservice`, YouTube `kenmoredesign`.
  "2.5M+ users daily" is the right figure (not 1.5 million); 19 years (not 18). Main platforms MT4, MT5, cTrader,
  TradeLocker; DXtrade, Match-Trader and xOpenHub may be named but get no logos (partly competitors).
- The pictures on the two Agentic CRM pages are illustrations, not product screens.
- Test leads on dev are allowed.

Follow-ups, not built:
- **About 2026-12-10 (two weeks after the build): plan item 8, option (a).** `/forex-solutions/forex-crm/` (page 421) heading
  and title start with "Forex CRM"; `/forex-solutions/forex-crm-system-explained/` gets a narrower title and a link to the
  product page; no redirect; 12 languages. Evidence and wording in ops `wordpress/seo-2026-11/PLAN.md` item 8 and
  `audit/out/AUDIT.md` finding 2. Only after the rollout of the build has been measured.
- **Referrer to SendPulse:** the handler now reads `refSite` and stores it in the lead log (`_request.ref_site`). To send it:
  create a text contact attribute "Referrer" in SendPulse, then add `'ref_site' => ['name' => 'Referrer', 'type' => 3]` to
  `$attr_map` in `sage/app/actions.php`.
- **Text corrections: done on dev 2026-11-27** (Alex approved the narrow route): 18 -> 19 years and 1.5 -> 2.5 million
  users in 794 stored texts of 68 English pages and their translations, number only, no post saved, no re-translation
  (ops `wordpress/seo-2026-11/textfix/`, log in `build/orchestrator/CHANGES.md`). Left for Alex: the Forex listicle
  (post 20045) still says about Kenmore that its pages show "19+ years" on one and "18+ years" on another.
- **LinkedIn Insight tag:** Alex wants it removed. It is inside the tag manager container GTM-TZW9SC6J, not on the
  site: he removes it there.
- **Delete in SendPulse:** test contact "SEO CacheTest" (`seo-cachetest@kenmoredesign.com`), dev lead-log row 60.
- robots.txt on www (prepared change, hand step), the real tag-manager test on dev, a full "after" backup of dev (root
  window), canonical re-crawl on www after the rollout (dev prints no canonical while `blog_public` is 0).

### 2026-11-26 23:59 UTC: full backup of dev after the SEO build; disk space
- `/var/backups/kenmore-ops/kdsites/seo-2026-11/dev-full-after-2026-11-26_235914.zip` (2,718,279,938 bytes, 36,094 entries,
  dump 316 MB inside, sha256 584b1313…e4b07d84), made with ops `wordpress/seo-2026-11/phase0/dev-full-backup.sh --run after`.
  It includes the review round (header animation back, no slide-1 picture on phones, company facts in the markup), the
  number corrections (18 -> 19 years, 1.5 -> 2.5 million, 12 languages, no post saved), the Japanese agentic page
  re-translation and the two new listicle hero images (attachments 20386, 20387). The "before" backup of 14:25 is beside it.
- **Disk after it: 8.0 GB free of 75 GB (89%).** `/var/backups/kenmore-ops/kdsites/` holds 33 GB: eleven older full
  archives of about 2.5 GB each (`dev.zip` 2026-07-20, three `dev-backup-*` of October, seven `live-restorepoint-*` from
  2026-10-21 to 2026-11-25) plus the two of this job. A deploy writes another live restore point of about 2.5 GB.
  Nothing was deleted; which old archives may go is Alex's call.

### 2026-11-27 00:03 UTC: robots.txt on www changed (the only www change of the SEO job; Alex: "go ahead with robots.txt on www")
- **Why:** Alex's live URL test in Search Console showed 29 of 159 page resources not loaded, the site's own CSS and JS
  among them as "Googlebot blocked by robots.txt" (`/wp-content/cache/…`, `/wp-includes/…`, and everything with `?ver=`).
- **What:** `/var/www/html/kdsites/site/robots.txt`: lines `Disallow: /wp-includes/` and `Disallow: /wp-content/cache/`
  removed, `Disallow: /*?*` became `Disallow: /*?s=`. Everything else unchanged (CRLF line endings, owner
  www-data:www-data, mode 775). New md5 = ops `wordpress/seo-2026-11/rollout/robots.txt.www-new`.
- **How:** root window, `ssh root@kd-site 'bash -s -- --run' < wordpress/seo-2026-11/rollout/www-robots-apply.sh`
  (checks the old md5, backs up, writes, verifies, prints what the origin serves).
- **Backup and undo:** `/var/backups/kenmore-ops/kdsites/seo-2026-11/robots.txt.www-before-2026-11-27_000346`;
  `cat <that file> > /var/www/html/kdsites/site/robots.txt` as root.
- **Cloudflare** caches `/robots.txt` for 8 days (`max-age=691200`): until Alex purges that URL, visitors and crawlers
  can still get the old file from the edge. The origin serves the new one (checked with `--resolve` on the host).
- Internal search (`/?s=`), `/wp-admin/`, `/wp-login.php`, `/feed/` stay disallowed. URLs with tracking parameters are
  crawlable now; they carry a canonical to the clean URL.
- The file is in the deploy's PRESERVE list, so a later deploy does not touch it.

### kenmoredesign.com, 2026-11-27: SVG images blown up in the cached page (WP Rocket), round 2 on dev

- **Mechanism (applies site-wide, www and dev):** WP Rocket's "Add missing image dimensions" (`image_dimensions` = 1)
  writes `width`/`height` on every `<img>` that has none when it builds the cached page. For an SVG it takes the
  numbers from the viewBox. SVGs exported with `width="100%" height="100%"` have no natural size, so the cached page
  gets e.g. `width="3289" height="2336"` and the image renders at that size unless theme CSS sets a width.
  Logged-in users and `?nc=` requests get no WP Rocket output, so the page looks right to an editor. The numbers are
  rewritten at every cache rebuild (page save, cache clear, 24 h cron), which is why manual fixes never held.
- **Trader's Room (page 31) and Prop Firm Dashboard (5118), template `template-traders-room.blade.php`:** fixed on
  dev in the theme: `main.css` block `kd:timeline` (`.timeline-section.traders-room .sub-image img{width:auto;height:auto}`,
  right-to-left geometry, phone and tablet layout of the timeline) and `data-no-lazy` on the dotted-line images.
  Replay: ops `wordpress/seo-2026-11/build/timeline/CHANGES.md`. Not on www until the deploy.
- **Solutions hubs (pages 10, 4268), `template-solutions.blade.php`:** first two cards without `wow fadeInUp`
  (`build/solutions-cards/CHANGES.md`).
- **Same cause elsewhere (40 English pages checked, not changed):** contact page WhatsApp/Telegram icons 60 px
  cached against 90 px; some menu icons 25 against 35 px; phone header logo box 231 against 151 px wide. Nothing
  broken. Before judging any image size on this site, compare the plain URL with `?nc=1`.
- **Check a new SVG before using it in a template:** if its root tag has `width="100%"`, give the `<img>` a CSS
  width or export it with pixel sizes.
- **Open, Alex to decide (`build/timeline/QUESTIONS.md`):** time-badge wording in tr/ar/ko translations (Turkish
  badges say p.m.), half-translated "ROOM FOR GROWTH" / "READY TO FUND" badges, right-to-left pages keep the
  left-to-right step layout.
- dev's full "after" archive (2026-11-26 23:59) predates these three theme-file changes.

### kenmoredesign.com, 2026-11-27: SEO build rolled out to www by Alex (about 14:30–14:50 UTC)

- Checked 15:00 UTC, read-only: ten key theme files identical on www and dev; Polylang `browser` 0; `blog_public` 1;
  `kt_auto` 1; canonical printed; Organization markup with legal name and founding date; SoftwareApplication on
  the Forex CRM page; tag-manager and chat snippets held back (`type="text/plain" data-kd-consent`), real
  container GTM-TZW9SC6J; banner test with beacons aborted: nothing third-party before a choice or after Reject
  except `cdnjs.cloudflare.com` (jquery-validate, only in the uncached page), trackers and chat after Accept;
  timeline pages render the same cached and uncached; `/blog/` and `/blog/page/2/` answer 200 in 12 languages.
- **Still wrong at 15:00 UTC:** `wp-rocket-config/www.kenmoredesign.com.php` has
  `$rocket_cache_mandatory_cookies = 'pll_language'` (the deploy does not carry this file). Cookieless visits are
  uncached (0.52–0.57 s). Needs WP Rocket > Save Changes, then Clear and preload. Lighthouse on www waits for it.
- LinkedIn tag still in the GTM container. Test lead on www not sent (no go-ahead).
- Open items of the job: ops `wordpress/seo-2026-11/OPEN-ITEMS.md`. Brief for the next review round (not before
  2026-12-10, better from 2026-12-28): `wordpress/seo-2026-11/NEXT-AUDIT-PROMPT.md`.

### 2026-11-27 15:57 UTC: www crawl after the deploy

All 2,826 audit URLs re-crawled on www and compared with the audit crawl (ops
`wordpress/seo-2026-11/build/orchestrator/verify/crawl-www-after/`): all 200; canonical, hreflang, H1, robots
and language attributes unchanged on every URL; only `/ja/forex-solutions/agentic-forex-crm/` has a new title
and description (the logged re-translation of post 19503); `PostalAddress` on every page, `SoftwareApplication`
on 48. Still open at 15:57 UTC: the WP Rocket config on www requires `pll_language` (file dated 2026-10-22), so
all 2,826 responses were uncached. Open list: ops `wordpress/seo-2026-11/OPEN-ITEMS.md`; brief for the next
review round: `NEXT-AUDIT-PROMPT.md` in the same folder (not before 2026-12-10).

### 2026-11-27 16:15 UTC: how to make WP Rocket rewrite its config on www (correction)

"WP Rocket > Settings > Save Changes" (written above twice) is wrong for WP Rocket 3.22: the Dashboard tab has no
save button, and `rocket_after_save_options` (`inc/admin/options.php:83`) hangs on `update_option_wp_rocket_settings`,
which WordPress fires only when the stored value changes. On dev the file was rewritten because the build changed
Polylang's `browser` option through WordPress (`pre_update_option_polylang` hook in
`inc/3rd-party/plugins/i18n/polylang.php`); the deploy copies the database, so no hook ran on www. Way that works:
change any real setting and save (e.g. Advanced Rules > "Never Cache URL(s)": add `/kd-save-test/`, Save Changes,
remove it, Save Changes), then Clear and preload. With Polylang `browser` = 0 (www: 0) the rewritten file has
`$rocket_cache_mandatory_cookies = ''`. The plugin has no WP-CLI command. Also seen in Alex's screenshot: the
WP Rocket licence on www expired 2026-05-02 ("error updating the plugin"); version 3.22.0.2.

### 2026-11-27 22:45 UTC: www after the WP Rocket config rewrite

- Alex made a real settings change in WP Rocket on www at 22:16 UTC; the config now has
  `$rocket_cache_mandatory_cookies = ''`. Cookieless first visit: cached page in 0.09–0.14 s on desktop and phone
  (0.52–0.61 s before). Banner on the cached page: no request outside www before a choice or after Reject.
- Lighthouse 13.6 on www (median of 3, 22:20–22:35 UTC): phone 99 on six baseline pages, 86 on the home page
  (before 44–72); desktop 100 on all seven (before 54–90). Table: ops `wordpress/seo-2026-11/REPORT.md`.
- Two defects of the build found by it, fix session `polish` started on dev (ops
  `wordpress/seo-2026-11/build/polish/`): `blog_img_tag()` in `sage/app/blog.php` drops the empty `alt` attribute
  (its print loop skips empty values); on the phone home page the background of the section under the hero
  (`prop-firm-web-solutions-bg.svg`, 804 bytes) reaches 113 px into the first screen and is lazy-loaded, so it is
  the LCP element at 3.1 s.
- LinkedIn Insight tag: at 22:19 UTC the published container GTM-TZW9SC6J was still version 11 with the tag
  (`__bzi`, partner ID 290642); Alex had removed it in the workspace. Needs Submit > Publish.

### 2026-11-27 22:55 UTC: round 3 on dev (`polish`), not yet on www

dev differs from www in two theme files (ops `wordpress/seo-2026-11/build/polish/CHANGES.md`, backups there):
`sage/app/blog.php` (`blog_img_tag()` prints `alt=""`; md5 `bbf6bda157aafaf1c5514cf65fa1f835`) and
`sage/resources/views/partials/content-home.blade.php` (line 38, `data-no-lazy="1"` on the background under the
hero; md5 `62f20c56f5b34b62c18581cb23628717`). Verified on dev (card images `alt=""` in 4 languages; phone home LCP
3.1 → 2.6 s; screenshots pixel-identical). Reaches www with Alex's next deploy, then a WP Rocket cache clear.
`~/polish-lint/` in claude's home on kd-site is a leftover lint helper of that session.

### 2026-11-30: GA4 counts about a quarter of the visitors since the banner (www)

Alex asked why GA4 shows 9 organic users a day against 30 Search Console clicks. Checked: Tag Manager container is
version 12 (LinkedIn tag gone); on "Accept" GA4's `page_view` is sent within 0.3–0.7 s on the landing page with
`dr=https://www.google.com/` (ops `wordpress/seo-2026-11/build/orchestrator/verify/www-after/consent-landing.js`,
beacons aborted). GA4 organic sessions were 29–55 a day up to 26 Nov, 22 on 27 Nov (deploy day), 9 on 28 and 29 Nov;
Search Console clicks stayed at 28–41 a day. So about one visitor in four accepts; the rest reject or ignore the
banner and are not counted (plan item 7, decision D5 "all visitors"). EEA + UK + Switzerland are 14% of GA4 organic
sessions (31 Oct – 29 Nov; US 12%, Iran 9%, India 8%). Open decision for Alex: banner only in those countries
(country from Cloudflare, e.g. same-origin `/cdn-cgi/trace`), tags at once elsewhere. Not built.

### 2026-12-01: round 4 on dev, not yet on www (Agentic pages repair; banner only in Europe)

Two Opus sessions, logs in ops `wordpress/seo-2026-11/build/agentic-mobile/` and `build/consent-geo/` (each with
`CHANGES.md`, `backup/`, `after/`). www untouched. Six theme files on dev now differ from www: these four, plus the
two of round 3 (`polish`).

**A. Agentic pages (19488, 19550 and translations): three regressions from this job, live on www since 2026-11-27.**
Alex reported "blown up images and the dotted line in the wrong place" on phones. Measured on www:
- Phones: a dotted line through text and pictures of the timeline (9 pieces per page). Cause: the `kd:timeline`
  block in `main.css` (session `timeline`, for Trader's Room / Prop Firm Dashboard) uses selectors starting
  `.timeline-section.traders-room`, which also match the Agentic timeline (`.timeline-section.traders-room.afc`).
  The Agentic pages carry their own phone layout in a scoped `<style>` in post_content (no line).
- Desktop (1200 px and wider): all 7 timeline pictures 1000 × 750 instead of 489–643 px wide, text squeezed, badges
  off the edge. Same block, rule `.sub-image img{width:auto;height:auto}`.
- Forex page, phones: top picture 1000 × 667 on a 390 px screen. Cause: `.brief-section .section-image img
  {height:auto}`, printed inline by `views/partials/head.blade.php` (session `first-screen`); on these pages
  `.brief-section` wraps the whole page content.
Fix on dev (theme CSS only, no post saved): in `main.css` and
`scss/components/sections/_timeline-section.scss`, 38 selectors of the block became
`.timeline-section.traders-room:where(:not(.afc)) …` (`:where` adds no specificity; needs Safari 14+), part 9
(badge text direction) left unscoped; one new rule under 767 px,
`.brief-section .afc.traders-room-first-section .section-image img{width:100%;height:auto}`. md5 `main.css`
`8dc6ded5…` → `c68961318fad7f36d33c01f0f049cc4d`, SCSS `60854e7d…` → `bb369963d9bd33e06a327c9e1f86e961`.
Checked by the orchestrator on dev (en + ar, 390 and 1440, both pages): no line, top picture 360 × 240, timeline
pictures 575/643/489/643/575/643/600 wide; session: 360 layout runs in 12 languages equal to the stylesheet of
before 2026-11-27 except the Forex top picture (now full width uncropped; was 385 × 257 cropped), Trader's Room and
Prop Firm Dashboard 36 of 36 screenshots identical. Rollout: copy the two files, clear WP Rocket page cache and
`cache/min/`, then check the page's `main.css?ver=` URL answers 200 (a 404 fetched right after a purge is cached by
Cloudflare). **Lesson: a rule written for one template's class must be checked against every page that carries the
class in its own content; page content on this site reuses template classes (`traders-room`, `brief-section`,
`section-image`).** Method to see a page under another stylesheet without touching a host:
`build/agentic-mobile/ref/swapcss.js`.

**B. Cookie banner only in the EU/EEA, UK and Switzerland (Alex's decision 2026-12-01; replaces D5 "all visitors").**
`sage/app/consent.php` (md5 `caec001e…` → `41faf3efdf1c2f95e74436a950c190bb`) and
`resources/assets/kenmore/js/consent.js` (`39831e50…` → `5fdba3396ca2dd1c7941ad86a69b621f`); `consent.css`
unchanged. For a visitor with no stored choice the head script asks same-origin `/cdn-cgi/trace` (Cloudflare; only
the `loc=` line is read; 2 s limit) and keeps `in` or `out` in `sessionStorage` `kd_region`. Inside (39 codes in
`consent_region()`: EU 27, IS LI NO, GB, CH, GF GP MQ YT RE MF AX) or country unknown (error, timeout, `XX`, `T1`):
banner as before. Outside: no banner, Consent Mode `update` granted, tag manager at once, chat after `load` + idle
(stand-in bubble until then). A stored `kd_consent` choice always wins; "Cookie settings" works everywhere.
Switches: `define('KD_CONSENT_EVERYWHERE', true)` or filter `kd_consent_region_only` → false (banner for everyone);
filter `kd_consent_region` (country list); `KD_CONSENT_OFF` as before (no banner at all). Orchestrator check on dev
(`build/orchestrator/verify/consent-geo/geo-check.js`, 22 cases, supplied lookup answers): real (DE), GB, CH, T1, 404
→ banner, no third-party request; US, IN → banner never, tag manager and chat requested, `update` granted; stored
`1r` → nothing anywhere, stored `1a` → everything anywhere, no lookup. Rollout: copy `consent.php` first, then
`consent.js`, clear WP Rocket page cache; undo in the reverse order. Not verified: real tags and real chat (dev has
stand-in IDs), other browsers, the switches inside WordPress. Open for Alex: banner text for visitors outside who
open "Cookie settings" ("only set if you accept" is then untrue), the country list (Turkey, Brazil, South Korea;
Gibraltar and the Crown Dependencies are not on it).

Scan after round 4 (www, read-only, 2026-12-01; ops `build/orchestrator/verify/agentic-mobile/hero-rule-scan.js`): on
the 237 English pages at 390 and 1440 px the `head.blade.php` rule changes the size of one picture only, the Forex
Agentic top picture on phones (fixed on dev); `.timeline-section` exists on four pages only (Trader's Room, Prop Firm
Dashboard, both Agentic pages). Translations were not scanned.

## 2026-12-03: incident (www and dev compromised); ops `wordpress/incident-2026-12-03/`

Report: `/srv/incoming/kenmoredesign/review/incident-2026-12-03/report.md`.
- **Entry, both sites: WP Rocket 3.22.0.2.** The unauthenticated `rocket_beacon` (admin-ajax) stores
  "preload fonts" in `wp_wpr_preload_fonts`. With **Host Fonts Locally** on, WP Rocket fetches the
  stored "Google Fonts" CSS (attacker host + `//fonts.googleapis.com/css2/` in the path) and saves
  each `@font-face` src with `../` traversal, so PHP lands anywhere www-data can write.
  - Fixed in 3.24.2.
  - Both switches have been off on www and dev since 2026-12-03 11:50.
  - `lazyload_css_bg_img` is absent from `wp_rocket_settings` (= off).
  - Alex holds 3.22.0.2 for about a week.
- **dev, 2026-11-30 02:37–11:54:** a different group, four webshells, cleaned up by themselves.
- **www, 2026-12-03 03:43:** 180.245.206.246 dropped the Lumina backdoor, created admin ID 8 and
  ran gsocket via www-data's crontab until 11:36.
- Root checks found no root persistence and no other planted files. **Secrets on the whole box count
  as exposed from 2026-11-30 02:38** (shared www-data pool).
- **User 7 on www was `esteban`** (removed 2026-10-09). The Linux account `esteban` still exists:
  it has a password, is in `www-data` and `sftpjail`, and `Match Group sftpjail` enables password SFTP
  (chroot `dev2`).
- **Licences (2026-12-03):**
  - WP Rocket expired 2026-05-02 (`wp_rocket_customer_data`).
  - ACF Pro active until 2027-12-03.
  - An Elementor Pro option with `expires 01.01.2030` remains on www/dev, but the plugin is not
    installed.
  - broker4/prop4 ACF Pro 6.4.3 unlicensed.
  - victory: WP Rocket 3.10.8 unlicensed, WPML 4.3.2.
- **Who uses dev (14-day log):**
  - Alex 84.255.31.238 (and 88.203.75.216, whose is unconfirmed).
  - Ops `2a01:4f8:1c16:dcc1::1`/`188.245.16.25`.
  - kd-site loopback `2a01:4f8:1c1b:5646::1` (WP-Cron, Action Scheduler).
  - Calendly webhooks hit **www only**; nothing on www loads from dev.
- `/var/backups/kenmore-ops/kdsites/` holds restore points 10-21, 11-25 and 11-27. All are free of the
  IOC names; 11-27 passes `unzip -tq`. The restore-point zips leave out `*/cache/*` (e.g.
  `wp-rocket/views/cache/advanced-cache.php`).
- `wp` wrapper refuses `eval`. `wp_wpr_preload_fonts` rows of legitimate visitors keep arriving, a
  few per hour on www.

### 2026-12-03 (later): incident cleanup facts (ops `wordpress/incident-2026-12-03/CHANGES.md`)
- **MySQL root needs a password**; admin access for root scripts is `mysql --defaults-file=/etc/mysql/debian.cnf`
  (debian-sys-maint). `validate_password` policy **MEDIUM** (8+, mixed case, digit, special): letters+digits only is refused.
- All WordPress DB passwords, salts, the 6 www/dev WP passwords, SendPulse pair, Calendly key (www and dev
  differ) and codex-lb key were rotated 2026-12-03. **Restoring any backup from before then brings old secrets back:
  re-run the step 5 scripts.** KenmoreSAGE no longer has rights on kenmore_dev2.
- Six unserved wp-configs point at other servers' MySQL: `{corporate,executive,modern,progress}/site_old` and
  `clientsites/2sto/site_old` → 172.104.130.15, `ninjacharge/old` → 134.213.63.17.
- **dev is locked** (2026-12-03): `conf.d/kenmore-dev-access.conf` geo map (kd-site, Ops, Alex 84.255.31.238 and 88.203.75.216 pass) +
  basic auth `kenmore` (`/etc/nginx/dev.htpasswd`). New people need the password or a line in the geo map.
- Calendly webhook for www is subscription `68970478-…` (2026-12-03). Calendly refuses two subscriptions for one URL
  (409): rotating its key means delete old, then create. PAT lives only on Ops (`/srv/incoming/kenmoredesign/calendly-pat.txt`).
- esteban's Linux account locked and expired 2026-12-03 (still in sftpjail).
- Root on kd-site can't write a file owned by another user in /tmp (protected_regular); root scripts use a private dir.
- **2026-12-03 19:00: WP Rocket 3.24.3 on dev** (www still 3.22.0.2 until Alex deploys). Licence renewed: active to
  2027-12-03. 3.24.x adds WordPress Abilities (`wp-rocket/set-option`, admin only) whose allowlist includes the font and
  CSS-background settings, and an MCP/OAuth server that stays off unless the "MCP Adapter" plugin is installed.
  **Deploy caveat:** the deploy keeps www's `advanced-cache.php` and copies settings already marked 3.24.3, so WP Rocket's
  upgrade does not run on www: regenerate www's `advanced-cache.php` after a WP Rocket version change (steps in ops
  `wordpress/incident-2026-12-03/CHANGES.md`). A plain settings save does not rewrite it.
- **2026-12-03 19:38: deploy and refresh no longer copy or check `wp-content/uploads/kd-blog/`** (blog-card images the
  theme makes on first view; each site keeps its own). Before, www made new ones right after every deploy and the next
  guard stopped on them. Backups of the previous scripts: `/var/backups/kenmore-ops/kdsites/*.before-2026-12-03`.

### 2026-12-04: marketing review of kenmoredesign.com (read-only), facts worth keeping

Job: marketing repo `~/marketing` (kenmore-marketing), `review-2026-12/`; one page in `SUMMARY.md`, plan in
`PLAN-PHASE-2.md`, open list in `OPEN-ITEMS.md` (replaces ops `wordpress/seo-2026-11/OPEN-ITEMS.md`). Nothing was
changed on www or dev.

- **www after the 2026-12-03 deploy (checked 2026-12-04):** the six round 3/4 theme files have the same md5 on www
  and dev; WP Rocket 3.24.3; `$rocket_cache_mandatory_cookies = ''`. A re-crawl of all 2,826 URLs without cookies:
  all 200, all from the cache (median first byte 0.13 s), all self-canonical.
- **Lead log:** table `leadlog_kenmore_sage` on www, first row 2026-10-09. Its `country` column is Cloudflare's
  header at submit time (reliable); the payload's `ip_country`/`first_page` were frozen by the cached page until
  2026-11-27; `_request.{ip_country,first_page,ref_site}` exist since then. The `wp` wrapper's name for www is
  `site`. Export without names, emails, phones or messages: `ssh kd-site 'sudo /usr/local/lib/kenmore-ops/wp site
  db query' < ~/marketing/tools/leadlog-no-pii.sql`. 105 real enquiries 2026-10-09 → 12-04 (about 13 a week).
- **Lead path history:** archived copies of `actions.js` show the forms posting to HubSpot (portal 7135267) until at
  least 2026-02-06 and to the site's own handler (SendPulse) by 2026-04-28. PostHog shows submits being handled in
  July–August 2026, so the 2026-10-07 statement "forms did not post until 2026-09-10" is not confirmed; open until
  Alex sends SendPulse/HubSpot counts (marketing `review-2026-12/A-performance/evidence/q1-lead-form-evidence.md`).
- **nginx logs:** www logs to `/var/log/nginx/access.log` (vhost `000-default`), readable by claude (group `adm`),
  14 rotations = 15 days; client address from `CF-Connecting-IP`. AI crawler / referral extract:
  `ssh kd-site 'zcat -f /var/log/nginx/access.log*' | python3 -I ~/marketing/tools/ai-log-extract.py --out <dir>`.
  Claude Code's WebFetch arrives as `Claude-User` from Anthropic's addresses, not from Ops.
- **Tag manager (GTM-TZW9SC6J v12):** the WhatsApp/Telegram click triggers look for `wa.me/16173814194` and
  `t.me/KenmoreDesignLLC`; the site links to `wa.me/16178580644` and `t.me/KenmoreDesign`, so GA4 has counted no
  click since November. No success event exists for a form submit (`Submit_form` fires on the click).
- **Exposure, not fixed:** `/wp-json/wp/v2/users` lists the six author logins (incl. `admin`); no security headers;
  `chat.kenmoredesign.com` login page indexable; `web.kenmoredesign.com` still resolves (A → 54.77.213.9, an EC2
  address in eu-west-1 that does not answer on 80/443).
- **Content facts:** English `/support-guides/<child>/` pages are password-protected and `noindex`; their 99
  translations are password-protected but `index, follow`. The prop FAQ hub is headed "FOR ESTABLISHED PROP FIRMS".
  Price ("from USD 1,500/month, free setup") is on `/forex-solutions/forex-crm-pricing/` and two more pages only.
  `/ku/` is still announced as `ckb`. Two translated posts print "Array" (Spanish KYC/AML post, French mobile-app post).
- **Google:** March 2026 core update 2026-03-27 → 04-08 (the step in the commercial pages), May 2026 core update
  05-21 → 06-02, November 2026 core update 11-10 → 11-24, "December 2026 core update" announced 11-24 and still
  running on 12-04. Translations were first shown by Google on 2026-06-18.
- Dates owed: GA4 for 4 Dec (2026-12-05), Search Console hack checks again (2026-12-11), before/after of the
  27 Nov build from 2026-12-28 (`~/marketing/NEXT-AUDIT-PROMPT.md`).

### 2026-12-04 (evening): lead history from the HubSpot export, AI panel, partner list

- **HubSpot export** (Alex): `/srv/incoming/kenmoredesign/all-contacts hubspot.csv`, 2,720 contacts, 2020-02-10 →
  2026-04-27. Personal data: never copy it; counts only, with `~/marketing/tools/hubspot_aggregate.py`.
  The last site-form contact is 2026-04-27 10:29 and the last email sequence started 10:31: **the forms were
  switched from HubSpot to SendPulse on 27–28 April 2026.** Form contacts 35–48 a month until then; SendPulse held
  593 contacts on 2026-12-04 (Alex). So no large silent loss of leads. In HubSpot 68–87% of form leads were put
  into an email sequence and 40–60% booked a meeting through HubSpot's booking link; the sequences were rebuilt
  in SendPulse (next entry). HubSpot's lead statuses were **not kept up to date** (Alex, 2026-12-04): real
  wins were 2–5 a month until 2026, about 80% from organic search; do not count wins from the export. Write-up: `~/marketing/review-2026-12/orchestrator/HUBSPOT-ADDENDUM.md`.
- **Content contradiction on www:** the forex list (post 20045) says of Kenmore "Most prop firm implementations
  carry a one-time onboarding fee"; `/prop-firm-faqs/pricing-billing/` says no setup or onboarding fees.
- **AI panel baseline 2026-12-04:** 30 fixed questions (`~/marketing/review-2026-12/D-ai-visibility/panel/panel-v1.json`,
  never edit), 245 answers (Claude with and without web search, 12 Perplexity-search models). Kenmore named in
  0 of 56 "how to start" answers; non-brand answers: Claude web 11/25, Perplexity main models 32/125.
- **Partner list:** `~/marketing/outreach/partners.csv`, 155 companies (25 verified); Alex's working file, keep
  his four status columns (`tools/refresh_outreach.py` does).

### 2026-12-04 (late): SendPulse read through its API (read-only)

- Keys in `~/.config/claude-seo/marketing.env` (`SENDPULSE_CLIENT_ID` + `SENDPULSE_API_SECRET` give the token;
  `SENDPULSE_API_ID` does not). Reader: `~/marketing/tools/sendpulse_read.py` (GET, plus the two POST "search"
  calls `/crm/v1/contacts/get-list` and `/crm/v1/deals/get-list`; refuses everything else; writes no names, emails
  or phones). SendPulse's API description: `https://login.sendpulse.com/api/crm-service/v1/openapi/en`.
- 594 contacts, first on 2026-04-28; 13–33 new contacts in every week from 27 July to 4 October 2026. **The
  2026-10-07 lead-funnel statement "forms did not post until 2026-09-10" is wrong** (kd-lead-funnel REPORT).
- Nine automations built 23–29 April 2026: Main (746 starts, 1,166 emails), Pre-Demo Generic (182 / 1,108),
  Post-Demo Prop/Retail (19 / 3 starts), Proposed Prop/Retail (2 / 2), two Future Potential flows not running
  (0 emails). One pipeline (NEW, Pre-Demo Generic, Post-Demo Prop/Retail, Proposed Prop/Retail, FUTURE POTENTIAL;
  no won/lost step): 352 deals in NEW, 187 in FUTURE POTENTIAL. No campaigns, chatbots or WhatsApp flows.
- Calendly bookings sit on the contact as `cal_status` etc.: 146 since April, about 20 a month. Since 2026-10-09
  (lead-log country) 17 of 27 bookers were in India, Pakistan or Africa and 6 in target regions; HubSpot's
  booking link had 45–65% from target regions in 2024 – April 2026. The `IP Country` SendPulse stored before
  2026-11-27 came from the cached page: do not use it.
- Write-up: `~/marketing/review-2026-12/orchestrator/SENDPULSE-ADDENDUM.md`; plan item S0 in `PLAN-PHASE-2.md`.
- The marketing repo was pushed to GitHub for the first time on 2026-12-04 (deploy key accepted).
- **SendPulse automation emails (2026-04-28 → 12-04):** 2,424 sent, 2,302 delivered, 44% opened, 7% clicked, no
  spam complaints; the pre-demo chasers get 23–36% opens and 1–5% clicks. Per-email statistics come from
  `GET /a360/stats/email/<block id>/group-stat`. SPF and SendPulse's DKIM (`sign._domainkey`) are published;
  **kenmoredesign.com has no DMARC record.**
- **Alex, 2026-12-04:** most booked demos take place and most are time-wasters; HubSpot's chasers worked much
  better; emails for the "Future Potential" step are on his list. The serious website prospects of Oct–Dec 2026
  came from the UAE by a direct link to `/demo/` (Calendly tag `kd-demo-page`) and booked within minutes.

### 2026-12-07: DNS zone of kenmoredesign.com (from Alex's Cloudflare export; nothing changed by a session)

- **There is no `web` record.** The zone has a wildcard `*.kenmoredesign.com A 54.77.213.9` (DNS only), so every
  name without its own record resolves there: `web`, `help`, `sage`, `mail`, any made-up name. 54.77.213.9 is EC2
  eu-west-1 and answered on none of 80, 443, 22, 25 on 2026-12-07. Advice given to Alex: delete the wildcard
  (`~/marketing/plans/6-security-hygiene.md`). Check after he does: `dig web.kenmoredesign.com` empty.
- **Later the same day Alex deleted the wildcard and the `ditto` record and switched on DMARC** (he confirmed the
  EC2 server no longer exists and that `help` is not in use). Confirmed from outside at Cloudflare's name server,
  1.1.1.1 and 8.8.8.8: `web`, `help`, `sage`, `ditto` and a made-up name are NXDOMAIN; `www`, apex, `dev`, `dev2`,
  `tour`, `chat` and MX unchanged; `_dmarc` = `v=DMARC1; p=none` with reports to Cloudflare DMARC Management
  (first report to read from 2026-12-21). The nginx vhost for `ditto.kenmoredesign.com` is still on kd-site
  (proxy to port 3000, nothing listening); removing it needs a root window. The lines below describe the zone as
  exported before these changes.
- Own records: `www`, apex, `dev`, `dev2`, `tour`, `ditto` → 78.47.190.199 (kd-site), `chat` → 49.12.224.143,
  all proxied. MX Google. TXT: SPF, Google DKIM, SendPulse DKIM (`sign`), google-site-verification. Three Amazon
  SES DKIM CNAMEs (one key live, two revoked on 2026-12-07). No `_dmarc` yet.
- The www database still names two wildcard-only hosts, both dead: `help.kenmoredesign.com` (`_menu_item_url` of
  menu items 1097 "Guides" and 1274 "Resources", and one post) and `sage.kenmoredesign.com` (old sender address
  in form settings and one option).
- SQL through the wp wrapper: a `REGEXP` with look-arounds over `post_content` hits MySQL's regex time limit
  (error 3699); nested `REPLACE` plus `LIKE` does the same job.

### 2026-12-07: lead form, tracking and user-list fix BUILT ON DEV (not deployed; www unchanged)

Job folder: ops `wordpress/lead-form-2026-12/` (brief, stage reports, `CHANGES.md`, `REVERT.md`, `apply-dev.sh`,
`revert-dev.sh`, `qa/`). Plans: `~/marketing/plans/3-demo-calendar.md` ("Built on dev"), `4-tracking.md`, `6-…` part B.
Alex's go that day; a sandboxed builder (`agent-run --profile ssh`) did the work in three stages; Alex deploys by hand.

- **On dev (sage theme), 12 files:** new `app/lead-form.php`, `app/rest-users.php`, `resources/assets/kd-lead-form.css`,
  `resources/assets/vendor/jquery-validate-1.19.1/jquery.validate.min.js`; changed `app/actions.php`, `app/setup.php`,
  `resources/functions.php` (line 62 loads the two new PHP files), `resources/assets/actions.js`,
  `partials/form.blade.php`, `partials/header.blade.php`, `partials/footer.blade.php`, `template.menu-partners.blade.php`.
  Options `kt_string_i18n`, `kt_string_locked`, `kt_theme_strings`: 14 new texts with 11 translations. No post saved.
- **Form:** two questions on every placement (also the PDF forms): `buyer_type` (radio, required; five fixed English
  values) and `still_needs[]` (ticks). Lists and wordings are constants at the top of `actions.php`. Two option labels
  ("a trading platform", "a website") are translated by the theme (`KD_OPTION_LABELS`), not by kenmore-translate,
  whose plain `str_replace` would rewrite the same letters inside Turkish and Kurdish sentences.
- **Handler:** values go into the lead log's `payload` JSON (no table change) and to SendPulse as "Buyer Type",
  "Still Needs", "UTM Source", "UTM Medium", "UTM Campaign", "Referrer" (text). **SendPulse creates a contact field it
  does not know by itself** (seen: four created at the first test lead). A refused contact is sent once more without
  the new fields (`created_partial`). The reply carries `X-KD-Lead: ok | ok-no-calendar | failed`; "something else"
  gets a thank-you and no calendar; a failed lead gets an error text with the WhatsApp and Telegram links.
- **Script:** events `lead_submit_ok` / `lead_submit_error` to `dataLayer` and PostHog (form kind, page type, buyer
  type, reason; nothing typed). Cookie `kdUtm` (last tagged link, 90 days) follows the cookie banner
  (`kd_consent=1a`, or `window.kdc.out`); without it the handler reads UTM from the posted `page_url`.
- **Calendly:** the marker moved to `utm_content` (`kd-demo-page` on `/demo/`, `kd-form-popup` after a form); the
  webhook accepts the old `utm_source=kd-demo-page` too and writes the visitor's UTM values on a contact it creates
  itself. The `/demo/` pages are not edited: an inline script is added by a `the_content` filter.
- **User list:** for visitors who are not logged in, `rest_endpoints` drops `/wp/v2/users*`, `rest_prepare_*` drops
  the author link, `oembed_response_data` names the site. Checked on dev with a made-up cookie: 404, no author.
  Five of six accounts still show their login as display name (Alex's to change).
- **Part C (job pages 22 + children, API pages 821 + children, post 9109) is installed and OFF:** `KD_PAGE_KINDS` in
  `app/lead-form.php` is empty until Alex confirms the list and the hr@ address.
- **Tests:** 55 Playwright checks in capture mode (`qa/test-lead-form.js`), five real submissions on dev (lead log
  rows 64–68; SendPulse test contacts 45337848, 45337867, 45337875, 45337907 for Alex to delete), revert rehearsed
  and fingerprinted. The old suite `sites/kd-lead-funnel/forms.js` no longer passes its "valid submit" without a
  buyer type: use the job folder's script.

**Lessons for the next theme job on kd-site:**

- **WP Rocket serves its own minified copy of theme scripts on plain addresses** (`wp-content/cache/min/1/…`, with
  `defer`) and keeps a copy as long as the file exists; `?nc=` bypasses it. On 2026-12-07 dev still served the
  `actions.js` copy of 2026-12-01 after the build. **Test a plain address too, after the cache is cleared.** On dev
  only wp-admin can clear it (WP Rocket › Clear cache): `wp rocket clean` does not exist in 3.24.3 and the cache
  folder is closed to `claude`. On www the deploy script empties the cache folders itself.
- The wp wrapper refuses `eval-file` ("it can print credentials or run arbitrary code"). A logged-in REST check has
  to be done by a person in wp-admin.
- With the validate script missing, the browser blocks a plain submit: the hidden `im` field is `required`
  ("An invalid form control with name='im' is not focusable"). Not fixed.
- dev's cookie banner treats the Ops box (Germany) as inside the consent region: tests that need tags or the UTM
  cookie must click Accept (`.kdc-y`) or set `kd_consent=1a`.
- My slip that day: I wrote a check file to `/tmp` on kd-site (removed at once) and printed the first 12 characters
  of dev's one-hour SendPulse token while checking the transient. Read a transient's state with a length or a
  yes/no, never its value.

### 2026-12-08: lead-form build on dev, after Alex cleared dev's cache (still not deployed)

- Alex cleared dev's WP Rocket cache. Plain addresses now serve the new form and WP Rocket's
  copy of the new script: `/wp-content/cache/min/1/wp-content/themes/sage/resources/assets/actions.js`,
  5,469 bytes, deferred. The validation script is not copied by WP Rocket (it is already
  minified): it loads from the theme path, deferred.
- The orchestrator's browser tests on plain addresses (`KD_PLAIN=1 node qa/test-lead-form.js`
  in ops `wordpress/lead-form-2026-12/`, capture mode): 55 of 55 passed. dev is ready for
  Alex's review and his deploy.
- Decisions by Alex: job applications go to `hr@kenmoredesign.com`; a "something else" lead
  receives the same SendPulse emails as every lead, so nothing is built there.
- Part C (19 English pages: 7 job, 11 API, 1 trader post) stays switched off until Alex says
  yes to the list; the list is written out in marketing `plans/3-demo-calendar.md`.
- dev has six accounts; for five (ids 1, 2, 3, 4, 6) the public name is the login in another
  letter-case. Only ids 2, 3, 5 and 6 have published posts. Bylines are plain text (no author
  archive link); the name is also in `<meta name="author">`, `twitter:data1` and Yoast's
  Person schema. Alex gives new names in the session; set with
  `wp dev user update <id> --display_name=…`.
- The site uses the block editor (no classic-editor plugin among the 24 active plugins), so
  the editor's Author list depends on the REST users route: the logged-in check of the
  user-list fix has to be made in the editor (Posts › a post › panel "Post" › "Author"). Still
  owed by Alex on 2026-12-08.

### 2026-12-08 (later): part C switched on on dev; how translations and language links really work

**Lead-form build, stage 4 (ops `wordpress/lead-form-2026-12/`, not deployed):** Alex decided:
job pages and the trader post lose the demo form, API pages keep it. On dev since 10:42 UTC:
`sage/app/lead-form.php` `KD_PAGE_KINDS` = job 22, trader_post 9109; 16 texts in the three
`kt_string_*` options. www unchanged; 48 browser checks passed. Public names of ids 2, 6, 3
are now "Alex S.", "Adil K.", "Nat J." on dev. The editor's Author list works with the
user-list fix (Alex's screenshot). dev's cache needs another clear by Alex before the last run.

After Alex's second cache clear (12:03 UTC) the plain-address runs passed (48 part C checks,
55 form checks): dev is ready for his review and deploy.

**A sandboxed worker's Claude login can expire overnight** ("Login expired, please run
/login", `hc` shows it as blocked on auth). A new `agent-run` gets a fresh login; keep the job
folder complete enough (brief, reports, CHANGES) for a new worker to continue.

**Language links and translations (ops `wordpress/language-links-2026-12/reports/stage-1.md`;
nothing changed yet):**

- The footer language switcher is ACF option `options_footer` (option id 235 on dev): a stored
  paragraph `#km-lang-switcher` plus a script that puts `/<lang>` in front of the current
  path. It fails wherever a translation's slug differs from the English one. `hreflang` and
  canonical tags are right (Polylang, Yoast).
- **kenmore-translate creates every translation with a suffixed slug** (`-2` … `-12`):
  `wp_insert_post()` runs before the post has a language, so `polylang-slug` cannot act. The
  English slug arrives with the first *update* of that translation (next changed save of the
  English post, or the plugin's "Fix slugs" tool). Three posts were never saved again: 18588,
  18931, 18932.
- **Saving an English post in the wp-admin editor while its translation jobs run unlinks the
  translations created since that editor screen was opened** (Polylang
  `PLL_Admin_Filters_Post::edit_post()` passes the screen's stale list to
  `save_translations()`, which replaces the group). The changed text then queues the
  languages again and a second post is made. That is the origin of the strays 18693 (ku),
  18699 (fr), 18964 (ko). A command-line save cannot do this.
- **Two jobs for one English post at once** drop a language from the group's list while the
  post stays tied to the group (strays 10904, 11218, 11247 of 2026-06-05).
  `action-scheduler action run <id>` does not hold back the background runner.
- **"Duplicate This" (duplicate-page 4.5.9) copies the `post_translations` tie.** A published
  copy's jobs then overwrite the original's translations. Pages 19017, 19018, 19019 are
  copies of 9750; group 122's eleven translations now belong to 19019, and 9750 has none.
- Check script (read-only): `language-links-2026-12/tools/check-language-links.sh [site]`.
- 54 published English posts have a stale `_kt_source_hash`: a normal save of any queues
  eleven jobs.
- 2026-12-08: Alex added six rules on dev in wp-admin › Redirection › Specific URL
  Redirections (ids 38 to 43: the six stray translations to the real ones); each answers 301.
  The screen stores `from` and `to` with the site's domain and `match` as the bare path, so a
  rule made on dev holds dev's domain until the deploy's search-replace rewrites it.
- The redirect plugin (`redirect-redirection` 1.4.0) has no WP-CLI command; a rule is one row
  in `wp_irrp_redirections` plus 16 in `wp_irrp_redirectionmeta`. `_wp_old_slug` redirects
  work but ignore the language and need the same date in the address.

### 2026-12-08 13:09 UTC: deploy guard stop, `terms 497 497 7706 -> 7705` (the auto-draft case, downwards)

Alex's deploy of the lead-form build stopped at the guard: the only database line was the terms
count, 7706 in the record and 7705 on www now; 0 file conflicts (339 changed files match dev).
Read-only findings: www has no auto-draft now; every `wp_term_relationships` row of www exists on
dev; dev has exactly one more, object 20389, an auto-draft of 2026-12-08 09:45:58 with language
`en` (tt 102), made when the editor's "Add New" was opened on dev. www's posts and metadata had
equalled dev's and the 7 December baseline at about 11:05 UTC. So the record of the 3 December
deploy most likely counted an auto-draft on www that WordPress's daily clean-up has since removed
(the record is root-only, so this is inferred, as on 2026-11-02 and 11-04). Advice given: readme
steps 3 and 4 (`--refresh-record` dry run, check the only db line is the terms count and no file
lines, `--refresh-record --run`, then `--run`). Note: dev's auto-draft 20389 travels to www with
the deploy and is counted in the new record; when WordPress deletes it on www (from 2026-12-15)
the guard stops again by one. A lasting cure is to leave auto-drafts' rows out of the guard's
third terms count, in both scripts (their guard block must stay identical).

### 2026-12-08 about 13:15 UTC: lead-form build DEPLOYED to www by Alex, checked from outside

After `--refresh-record` (the auto-draft count, entry above) the deploy ran. On www: the 12
theme files equal the build (ops `wordpress/lead-form-2026-12/build/`), new form and script on
plain addresses, user-list addresses 404 with a made-up cookie, no author data in posts, byline
"Alex S.", job pages and trader post as decided (48 browser checks), Alex's six redirect rules
301 (the deploy's search-replace rewrote their dev domain). www's lead log is
`leadlog_kenmore_sage` (columns id, created_at, status, sp_contact_id, sp_error, ip, country,
user_agent, payload JSON with `form_context`, `buyer_type`, `still_needs`, `_request`).
Lesson: Alex tested twice with "something else", saw no calendar and thought it was removed.
After a deploy that changes what a visitor sees after a submit, say in the hand-over exactly
which choice shows what, and test the main path with him. The calendar embed itself is the ACF
option `options_success_message`, returned by the handler for a created lead.

### 2026-12-08 afternoon: language repair and forex-list corrections ON DEV (not deployed), tags published

- **Tag Manager** container `GTM-TZW9SC6J` is at version 14: GA4 event tags `lead_submit_ok`
  and `lead_submit_error` (measurement ID `G-13ZZ9P3M3X`, parameters from five data-layer
  variables); `lead_submit_ok` is a key event in GA4. Tag Manager is loaded only after the
  cookie banner's Accept (or outside its region); with it loaded `dataLayer.push()` returns a
  boolean, without it a number. Check script: ops `wordpress/lead-form-2026-12/qa/www-gtm-check.js`.
- **Language repair on dev** (ops `wordpress/language-links-2026-12/`, `reports/stage-2.md`):
  new `sage/app/lang-switcher.php` (footer links from Polylang, filter on ACF field
  `field_5f88396c907f7`), `functions.php` list entry, option `options_footer` cleaned; 33
  translations renamed to the English slug; six strays drafted; group 122 mended; 29 new
  case-study translations (posts 20429 to 20457, groups 674 to 676, no Kurdish).
  Failed: `[19017,"ar"]` twice (translation service returned truncated JSON) and
  `[19880,"ja"]` (timeout). Post 13232 (no language) left published; it answers 404.
- **How kenmore-translate 1.7.38 calls the translation service** (read 2026-12-09): provider
  option `kt_provider` = `codexlb`, endpoint `https://jenny.tail768f53.ts.net/v1/chat/completions`,
  model `gpt-6.1-terra`, `stream: false`, no `response_format` for this provider (Codex LB
  answers 400 to `json_object`). Text runs are batched to about 8,000 characters per request
  (`translate_batch`), **but a single block is never split**; each request waits 120 s
  (`deepseek_request`), 1 + `kt_max_retries` (2) attempts. The changelog page 19880 is one
  `wp:html` block of 26 KB, hence the Japanese and Kurdish timeouts. A reply that is not valid
  JSON is rejected ("non-JSON / truncated content") and not kept anywhere: the Arabic failure
  of 19017 cannot be explained from the web server. Prompt for a session on the Codex LB
  machine: ops `wordpress/language-links-2026-12/CODEX-LB-PROMPT.md`.
- **Codex LB's side of those two failures** (report of a session on the LB machine, pasted by
  Alex on 2026-12-09; codex-lb 1.24.0, request metadata in its `request_logs`, no response
  bodies kept): the plugin's requests arrive under the API key name "WP-Translations".
  `gpt-6.1-terra` gives about 55 output tokens a second for this client, with almost no
  reasoning tokens (model default effort: low). The changelog request (3,960 input tokens)
  yields about 7,000 Japanese output tokens = 125 to 127 s, so it finishes 5 to 7 s after the
  plugin's 120 s wait; every retry still costs about 7,000 output tokens of quota. The six
  Arabic replies for page 19017 were HTTP 200, complete and of normal length (about 2,000
  tokens): not cut off, so most likely malformed JSON. The LB applies no output cap, waits
  600 s on non-streaming requests, and passes `response_format` through: `json_schema` with
  `strict` works in principle; `json_object` was refused by the upstream (2026-11-03) because
  the word "json" has to be in an input message, not only in the system prompt.
- **Codex LB test of 2026-12-09** (run on the LB machine with the WP-Translations key, both
  2.6 s, HTTP 200, valid JSON): the upstream accepts `response_format` of type `json_schema`
  with `strict: true`, and `json_object` once the user message contains the lowercase word
  "json". For the plugin: use the strict schema `{"translations": [string, …]}`. The original
  Arabic failure was not reproduced; the plugin should keep the raw reply when parsing fails.
- **WP-CLI saves without `--user=<administrator>` strip inline `<style>` and `<script>` from
  post content** (kses). Any `wp post update` of content on this site needs `--user=`.
- **`wp post update <id> -` takes the content from STDIN** through the wp wrapper, so no file
  on the host is needed.
- A translation job created with a start time one hour ahead and then run with `action run`
  cannot be taken by the background runner in between.
- **Forex list corrections on dev** (ops `wordpress/forex-list-corrections-2026-12/`): post
  20045 and its 11 translations, ten replaced places each, no translation job;
  `_kt_source_hash` of 20045 set to the new text's hash. The FAQ JSON-LD inside translated
  posts is English (the plugin does not translate `<script>` content).

### 2026-12-09: ops repo committed (decision 9); Kurdish address list

- Alex's yes to decision 9: the ops repo's job folders are committed and pushed (ops `f22feb2`).
  Images, raw crawls, fetched pages and test output under `wordpress/` are ignored from now on
  (`.gitignore`, list in ops `wordpress/NOT-IN-GIT.md`); `invoiceninja/wave-migration/` is held
  back until Alex says yes (client names and amounts).
- Kurdish on dev (after the language repair): 243 published Kurdish posts and pages (122 pages,
  121 posts), each with an English partner, each address the English one with `/ku` in front.
  List: marketing `plans/evidence/ku/ku-address-list.tsv`. English pages without Kurdish:
  19880, 19017, 19018, 9750.

### 2026-12-09 (later): Kurdish removal and machine-learning job page: go given, in preparation

Alex: "Agreed on kurdish language removal. go ahead." and "delete the machine learning position
line + page ... On all languages." Search Console's Top linked pages export of that day has no
`/ku/` address. Job folder ops `wordpress/kurdish-removal-2026-12/` (worker `kuremove`, Opus,
stage 1 read-only). It is applied on dev only after Alex has deployed what waits there (the
language repair and the forex list corrections were still not on www at 11:30 UTC). The job
page 8907 and its eleven translations go to the trash and answer 404, without a redirect.

### 2026-12-09 (afternoon): sessions for Alex; plugin job; how a sandboxed session becomes reachable

- **A session started with `agent-run` is not visible to other sessions' `/list-agents`** unless
  Claude is started with `--remote-control <name>` (and `--name <name>` for the prompt bar).
  With it, the session shows as "<name> · Remote Control" on Alex's account, also from other
  machines. Used for `nick-advisor` (job folder `~/marketing`, brief `NICK-ADVISOR-PROMPT.md`,
  Fable, edit tools off): Alex's development session on Jenny consults it about extending
  Nick (Hermes) with email and WhatsApp.
- `partner-qa` (Alex's Q&A session) got `~/marketing/GBP-CONTEXT.md` for the Google Business
  Profile work: the site's Organization markup gives two addresses (Gzira, Malta; 276 Fifth
  Avenue, New York), phone +1 617 381 4865, WhatsApp +1 617 858 0644. Nobody on this side has
  seen the listing.
- **Plugin job** ops `wordpress/kenmore-translate-1.7.39/` (Alex's go 2026-12-09): 300 s wait and
  no repeat after a timeout, strict `json_schema` for codex-lb, a log of unreadable replies,
  guards for editor saves, "Duplicate This", slug at creation and one writer per post. Stage 1
  read-only (worker `ktplugin`, Opus). The plugin is one file, the same on dev and www
  (md5 `79c1324b…`, version 1.7.38, delivered by ops `wordpress/kenmore-translate-codexlb/`).
- **Kurdish removal, stage 1 done** (ops `wordpress/kurdish-removal-2026-12/reports/stage-1.md`):
  Polylang deletes a language without deleting its posts, so posts go first; free Polylang has
  no WP-CLI command, but deleting posts, categories, the two language terms and the option
  entries by `wp` does the same; kenmore-translate's language list is Polylang's list.

### 2026-12-09 about 12:40 UTC: language repair and forex list corrections DEPLOYED, www checked

Alex deployed. www: footer language links from Polylang (22 of 22 browser checks on plain
addresses), 33 renamed translations with their old addresses redirecting, six strays as
drafts with redirects, 29 new case-study translations, the forex list corrected in 12
languages; lead-form pages unchanged (48 of 48). Kurdish and job-page removal started on dev
the same hour (ops `wordpress/kurdish-removal-2026-12/`, worker `kuremove2`).

### 2026-12-09 evening: Kurdish gone, machine-learning job gone, kenmore-translate 1.7.39: DEPLOYED, www checked

Alex's second deploy of the day (he reported it about 23:00 UTC). On dev since the afternoon, on
www since this deploy:

- **Languages: eleven** (en fr es ru tr zh ko ja he ar fa). The 244 Kurdish posts and pages, nine
  categories and both language terms are deleted; `options_footer` has no Kurdish link. Backup
  of everything deleted: ops `wordpress/kurdish-removal-2026-12/backup/ku-20261209T132516Z/`
  (decoded JSON in git, the hex `raw/` only on the Ops box), undo `revert-dev.sh`.
- **`/ku/…` redirects** are theme code, not plugin rules: `sage/app/ku-redirect.php` (md5
  `c8f77fcb…`, loaded from `resources/functions.php`), at `init` priority −10000, 301 to the
  English address with the query string kept, header `X-Redirect-By: kd-ku-redirect`. Table:
  ops `…/build/ku-redirects.tsv`, 585 rows. Check: `tools/check-redirects.sh [table] [host]`.
- **Machine-learning job:** page 8907 and its translations are in the trash and answer 404, no
  redirect (Alex's decision); the hiring pages list five jobs in every language.
- **kenmore-translate 1.7.39** (md5 `13633412…`; source and tests in ops
  `wordpress/kenmore-translate-1.7.39/`): waits 300 s (`kt_request_timeout`) and does not repeat
  after a timeout; sends codex-lb a strict `json_schema` (falls back once, `kt_schema_fallback`);
  logs unreadable replies (`kt_bad_replies`); one writer per post and per translation group
  through MySQL named locks; guards against a stale editor save and against "Duplicate This"
  copying the translation tie; the slug is right at creation. With it the two translations
  that had failed were made: `/ar/case-studies/ctrader-prop-firm-launch/` (20482) and
  `/ja/changelog/` (20483).
- **Checked on www from outside after the deploy:** code fingerprint of themes, plugins and
  mu-plugins equal to dev; 2,707 published posts on both; all 585 redirect rows pass; sitemap
  2,606 addresses, none with `/ku/` or the job page; job pages, API pages and trader post 51 of
  51; footer links 22 of 22 (`qa/test-switcher.js` with `KD_PACE_MS=350`); hiring page and
  footer seen at 1440 and 390 (`/srv/incoming/kenmoredesign/review/deploy-2026-12-09b/`).
- **Not tested by anyone yet:** the editor guard in a real wp-admin screen (no session can log
  in). Two throw-away drafts for that test, 20485 (en) and 20486 (fr), "KT 1.7.39 guard test …
  (delete me)", travelled to www with the deploy as drafts. Never delete them on www (the
  deploy guard counts posts); delete on dev, the next deploy removes them.
- **2026-12-10:** Alex closed the editor test ("consider it done"); dev showed no save of draft
  20485, so the editor guard was never run in a real screen. Both drafts deleted on dev; www
  keeps them until the next deploy. Baseline of `check-language-links.sh site` that day, all
  known: 13232 without language; 10904, 11218, 11247, 18699, 18964 and test draft 20486 in no
  group; group 159 names trashed posts (the machine-learning job pages, on purpose); category
  371 without language. The weekly marketing run repeats the check (`WEEKLY-PROMPT.md` 4b).
- **Lesson: one crawl of www at a time.** nginx limits each visitor address to 5 requests a
  second (`limit_req zone=one`, burst 20 on PHP; real addresses through
  `conf.d/cloudflare.conf`). Three of my tests at once got 429 answers, and the footer-link
  test alone did too once WP Rocket's cache was warm (pages answer faster than 5 a second);
  it now takes `KD_PACE_MS`. The access log showed 32 refusals, all for the Ops box's address,
  none for a visitor. `tools/check-redirects.sh` (about 2 requests a second) stays under it.

### 2026-12-07: Cloudflare firewall rule for the user list, tested from outside

- Alex added a WAF custom rule on kenmoredesign.com: `http.request.uri.path contains "/wp-json/wp/v2/users" and not
  http.cookie contains "wordpress_logged_in"` → Block. From outside: the plain path, `/users/1`, trailing slash,
  encoded letter and double slash answer 403; upper case gets WordPress's 404.
- **Login names still come out** (200, six accounts) through `/?rest_route=/wp/v2/users` and
  `/index.php?rest_route=…` (the rule reads the path only), with any made-up cookie named `wordpress_logged_in…`
  (the rule passes it, WordPress answers anyone), through `/wp-json/wp/v2/posts?_embed=author` and through
  `/wp-json/oembed/1.0/embed?url=<post>` (`author_url` holds the slug). No author sitemap; `/?author=1` → home.
- Later the same day Alex widened the rule: `(path contains "/wp-json/wp/v2/users" or (query contains "rest_route"
  and query contains "users")) and not cookie contains "wordpress_logged_in"`. Now 403 as well: `?rest_route=`
  plain, with encoded slashes, `/users/1`, `index.php?rest_route=`. Still 200 with the list: `rest_route=/wp/v2/user%73`
  (Cloudflare compares the query string undecoded), the made-up cookie, `_embed=author`, oEmbed.
- Lesson for later rules: a cookie-name exception at the edge can be imitated; the closing fix is in WordPress
  (users routes, embedded author and oEmbed author for visitors who are not logged in). Planned in
  `~/marketing/plans/6-security-hygiene.md` part B, to ship with the dev build of plans 3 and 4. Not built yet.

### 2026-12-06: start of marketing phase 2 (planning only; nothing changed on www or dev)

- **Alex's decisions, 2026-12-06** (full list: `~/marketing/PLAN-PHASE-2.md`, "Decisions that are yours"):
  Persian stays, with its lead form (aimed at Persian speakers outside Iran). `wa.me/16178580644` and
  `t.me/KenmoreDesign` are the right handles. Kenmore Design belongs in the forex list's "all six major platforms"
  group (the logos were missing when the article was written). Kurdish (`/ku/`) may be removed completely if it
  does no SEO harm. **Leads who still need a platform, a payment provider or a licence are valuable** (he refers
  them to partners, partners refer back): no text words "we don't do that" as a refusal, and the form records what
  the lead still needs.
- **One wording per fact: `~/marketing/FACTS.md`, approved by Alex on 2026-12-07 with changes** (the draft of
  2026-12-06 said "we introduce you to our partners at no cost"; he does not want client texts to say that we
  refer anyone on). As approved: the CRM from us; the client also needs a trading platform and a way to take
  deposits; **we assist the client in getting everything they do not have yet** (platform, payments, company
  set-up, licences, bank accounts) and they can start with us before it is all in place; a payment provider is
  not a condition (crypto and bank wires work). Not a payment provider; how funds are processed depends on the
  client's operations (PSPs, local depositors, physical location, crypto, bank wires); the CRM's payment system
  aggregator has **250+ integrations ready** and a provider not on the list is integrated in a few days (never
  "two included"). Live in two weeks or less from hand-over of the materials (domain, Cloudflare access,
  platform API access, payment-provider credentials). From USD 1,500 a month, free set-up, no revenue share, no
  per-account fees, billing from the day the system is operational, forex and prop alike; **no other price in any
  text** (no module prices, no mobile app price). Seven platforms (MT4, MT5, cTrader, TradeLocker, DXtrade,
  Match-Trader, xOpenHub), new ones when a client needs one. "2.5M+" = individual traders logging in to the
  clients' systems per day, each counted once. "135+ countries", "since 2007" / "19+ years", "24/7 human support"
  confirmed. Site texts this rules out are listed in that file ("What must not appear any more"): among them
  "250+ PSP integrations, two included" and "Kenmore does not provide the trading platform" in `/agent-guide.md`,
  and "You bring the trading platform license and a payment provider" on `/guides/`. Not confirmed by him:
  "fixed monthly fee", "no per-transaction fees" (`/llms.txt`, `/agent-guide.md`).
- **dev and www are identical on 2026-12-06** (read-only compare, method of seo-2026-11 README phase 0): 4,329
  posts/pages/menu items by content checksum, 499,633 postmeta rows, 17,488 theme and plugin files, uploads since
  mid-October. Nothing built is waiting for a deploy.
- **The October lead-form audit (`sites/kd-lead-funnel/REPORT.md`, "Remaining fixes, ranked") is still the open
  website work.** State in the www theme on 2026-12-06: fix 1 done (2026-10-09); fix 3 done (2026-11-26; referrer
  not yet sent to SendPulse); fix 4 not done (`actions.js` has no `dataLayer` or `posthog` call); fix 5 not done
  (`jquery.validate` still from cdnjs.cloudflare.com, `<form action="#" class="contact_form">` without `method`);
  no error shown on a failed submit; fix 2 (mail transport), 6 (server-side checks), 9 (logs), 10 (Contact Form 7
  6.1.7 still active; mu-plugin `populate-utm-fields.php` is a Forminator leftover) not done; no retention rule on
  the lead log (129 rows). List with what each needs: `~/marketing/UNFINISHED-WEB-WORK.md`.
- **Lead form, as read on www:** one partial `sage/resources/views/partials/form.blade.php`; `form_context` is
  `demo` or `pdf_download`; `sage/app/actions.php` maps fields to SendPulse attributes in `$attr_map`;
  `KD_CALENDLY_DEMO_UTM_SOURCE = 'kd-demo-page'` is how the Calendly webhook tells `/demo/` bookings from form
  bookings (the `/demo/` embed hard-codes that `utm_source`; the pop-up after a form passes no UTM). `actions.js`
  keeps `firstPage` (full URL, so UTM values are inside it) and `refSite` cookies. "Book a Demo" in the header is
  `<a href="#" data-modal="#contacts-modal">` on every page. The 2026-09-10 fix is described in a comment in
  `sage/app/setup.php` (validation script was loaded before jQuery).
- **`/ku/`:** 235 URLs; 230 are the English path with `/ku` in front (exceptions: `/ku/demo-videos/` and four
  posts ending `-9`). Search Console 2025-08-07 → 2026-12-03: 3 clicks, 1,494 impressions (first in June 2026) of
  about 9,800 site clicks; no enquiry from a `/ku/` page in the lead log; no outside referrer in 15 days of logs.
  Removal plan (nothing removed): `~/marketing/plans/10-kurdish-removal.md`; query: `~/marketing/tools/gsc_ku.py`.
- **Mail DNS, 2026-12-06:** SPF `include:_spf.google.com include:mxsspf.sendpulse.com include:amazonses.com ~all`;
  MX Google; DKIM published for Google (`google._domainkey`) and SendPulse (`sign._domainkey`); no `_dmarc`.
  `web.kenmoredesign.com` still → 54.77.213.9. `/wp-json/wp/v2/users` answers 200 to anyone; `/?author=1` 301s
  to the home page.
- **Forex list (post 20045) on www:** its Kenmore Design entry still says "Most prop firm implementations carry a
  one-time onboarding fee" (cons) and quotes the prop FAQ as it was before the 2026-11-13 copy change; drafted
  corrections: `~/marketing/drafts/forex-list-corrections.md`. The mobile-app update of 2026-11-25 is live
  (table says "iOS, Android", score 96.88).
- Mobile app pages: translated in 11 languages and live; both English pages (20266, 20276) carry a stale
  `_kt_source_hash`, so their next normal save re-translates everything. `/ja/changelog/` and `/ku/changelog/`
  serve the English page (no translation exists).
- **Marketing repo layout since 2026-12-06:** `ROADMAP.md` and `ROADMAP.html` are built from `roadmap.json` by
  `tools/build_roadmap.py` (edit the JSON only; a done task gets `"done": "<date>"`); detailed plans in `plans/`;
  `OPEN-ITEMS.md` is the only place for open questions.
- **Capturing the www home page for reference (2026-12-11):** a full-page screenshot taken without scrolling
  misses what loads late: the section grounds (`picture.section-bg` with `data-lazy-src`), the wow.js entrances
  and the counters (`.stats-section`, odometer, starts when in view; hidden below 600 px). Walk the page first.
  Ops `wordpress/home-redesign-2026-12/tools/capture-current.py` does it (GET only, hides the cookie bar `.kdc`
  and the chat bubble `.kdc-chat` in its own browser, saves each section and frames of the two moving sections).
  Demo data: trading account 620344 of the showcase forex trader is a cent account, so the mobile app's dashboard
  shows its balance in cents ("2,508,453¢") and the back office in dollars ("$25,084.53"); the app's Trading
  History account list shows dollars.
  Group names in the demo back office (read 2026-12-11, Groups & Accounts): none reads as forex. Trading
  account types of all three brands sit on MT4 groups `demoPPROP-USD` and `demoSPROP2-USD` or on a
  Match-Trader type without a group; in the client card 620344 shows an empty group badge. For the home page
  picture the card was captured with three labels written in the browser only (Alex allowed it):
  `tools/retake02.py retake`, labels in `tools/retake02-labels.json`. If Alex sets real groups, empty that
  file and run it again.
- **www home page type, measured 2026-12-11 (Chromium, 1440):** Roboto (`roboto-v51-*.woff2`, weights 400, 500,
  700, 900), letter spacing normal; H1 65 px / 900 / line 1.167; band titles (`.pc-title`) up to 72 px / 900;
  section titles (`.sc-title`) 36 px / 700; card titles 32 px / 700; body 20 px / 32 px and 18 px / 30 px;
  buttons 18 px / 700 uppercase; headings in Title Case. A page that tightens letter spacing or goes above
  this scale reads to Alex as "fonts very different from Kenmore sites".

### 2026-12-18: www /prop-firm-solutions/: top menu panels cut off by WP Rocket's lazy-render mark (not fixed)

- Found while capturing the menus for the Menu Design job (read-only). On `https://www.kenmoredesign.com/prop-firm-solutions/`
  the served HTML has `<header data-wpr-lazyrender="1" class="header …">`; WP Rocket's inline rule
  `[data-wpr-lazyrender]{content-visibility:auto}` then clips the Max Mega Menu panels at the header's lower
  edge (Chromium 1440: each open panel shows about 50 px). Setting `content-visibility:visible` on the header in
  the test browser shows the panels whole. The phone menu (`.mobile-top-nav-wrapper`, also marked) opened normally.
- The same day the header carried no such mark on `/`, `/forex-solutions/`, `/prop-firm-solutions/prop-firm-crm/`,
  `/forex-solutions/forex-crm/`, `/contact-us/`, `/blog/`, `/forex-solutions/traders-room/`,
  `/prop-firm-solutions/prop-firm-dashboard/`, `/fr/prop-firm-solutions/`, nor on dev's `/prop-firm-solutions/`.
  Other pages were not checked.
- www has WP Rocket 3.24.3 (file header; this file's plugin list above is older). Its code has the admin-bar actions
  "Clear Priority Elements" and "Clear Priority Elements of this URL" and the filter `rocket_lrc_exclusions`
  (grep in `inc/`). Proposed to Alex: clear the priority elements of that URL on www (not tested), and as a
  lasting guard exclude the header through the filter in the theme (dev change + deploy, not started).
- Evidence: ops `wordpress/menu-design-2026-12/current/prop-firm-solutions.html` and
  `current/live/panel-prop-1440-as-served-cut-off.png` (pictures are not in git).
- Menus as read on 2026-12-18 (WP-CLI on www): Main Menu 2 (4 items), Navigation 4 (12), Prop Firm Navigation 71
  (11), Partners Navigation 72 (6), API Navigation 73 (9); footer widget area `sidebar-footer` = `nav_menu-2`
  Overview (menu 5), `nav_menu-5` Forex Solutions (7), `nav_menu-3` Prop Firm Solutions (74), `nav_menu-4` More (3),
  8 items each. Full list: ops `wordpress/menu-design-2026-12/current/menus/ALL-ITEMS.md`.
- **Cleared 2026-12-18 about 16:56:** Alex ran "Clear Priority Elements of this URL" on www. Right after, the page
  (regenerated 16:56:12) had no `data-wpr-lazyrender` at all, elements carry `data-rocket-location-hash` and the
  beacon script `wpr-beacon.min.js` is back in the page: WP Rocket measures the page again in a visitor's browser
  and then marks the lower sections anew. Header `content-visibility: visible`, panel whole at 1440. Which elements
  get marked depends on that browser's report, so the header can be marked again; re-check after the marks return.
  Alex wants no lasting guard now (menu and home page are replaced soon). The test browser blocks non-GET
  requests, so it reports nothing to the beacon.
- **Re-check 2026-12-18 20:00 UTC.** Fetches every 10 min for 3 h: served copy still `cached@` 16:56:12, no marks.
  WP Rocket keeps the measurement in `wp_wpr_lazy_render_content` (columns used: `id`, `url` without trailing
  slash, `is_mobile`, `status`, `below_the_fold` = JSON list of `data-rocket-location-hash` values, `modified`,
  `last_accessed`; readable with `wp site db query`, SELECT on stdin). Rows 17 (desktop) and 29 (mobile) for
  `/prop-firm-solutions`, written 16:56:14 and 16:56:44: eight lower `<section>`s and `<footer>`, not the header.
  A stored row is applied only when the cached copy is next rebuilt (the served copy still had the beacon and no
  marks three hours after the row was written).
- The whole table was emptied at about 16:54 that day (854 rows at 19:58, oldest 16:54:08, ids restarted) and is
  being refilled at about 5 rows a minute; who or what reports them is not known. The header's hash is the same
  on every page (`f747693323f9a2dcffc744a401cc5b8f`). Four desktop rows of 843 had it in `below_the_fold`:
  `/tr/2022/03/03/the-making-of-kenmore-design`, `/tr/about-us`, `/ru/2022/04/20/forex-crm-provider-service-profile`,
  `/fr/2026/03/19/the-prop-firm-chargeback-problem-how-operators-protect-their-revenue`. Their served copies were
  unmarked at 20:00 (built before the rows); the mark comes with the next rebuild of each copy. Query to repeat:
  `SELECT url,is_mobile,modified FROM wp_wpr_lazy_render_content WHERE below_the_fold LIKE '%f747693323f9a2dcffc744a401cc5b8f%'`.
- **Cause, from the plugin's code** (`assets/js/wpr-beacon.js`): `_getElementDistance` (lines 316-319) =
  `max(0, rect.top + scrollTop - screen height)`; an element is pushed when its parent's distance is under
  `lrc_threshold` and its own is at or over it (line 384); threshold 1800, filter `rocket_lrc_threshold`
  (`inc/Engine/Optimization/LazyRenderContent/Frontend/Controller.php:200`). `.header` and
  `.mobile-top-nav-wrapper` are `position:fixed` in the theme, so `rect.top` stays near 0 and the distance equals
  the scroll position minus one screen. The beacon bails out when the page is already scrolled at init (line 1448)
  but then awaits other work before measuring, so a scroll in between can put the header over the threshold
  (reading of the code, not reproduced). Any fixed header needs `rocket_lrc_exclusions`; planned with the menu
  build (marketing `plans/home-redesign.md`, "Menu design"), not started.

### 2026-12-22: redesign build on dev (new home page, top menu, row, footer), checked; not deployed

- **State:** dev carries the approved home page and menus since 2026-12-22 01:28 UTC (build session, ops
  `wordpress/redesign-dev-2026-12/`: `HANDBACK.md`, `CHANGES.md`, `build/`, `backup/`, `apply-dev.sh`,
  `revert-dev.sh`). www is unchanged (fingerprints `baseline/*-before` vs `*-after`). Deploy is Alex's.
- **What it is on dev:** 53 files under `themes/sage/` (50 new: `app/kdm.php`, `app/kdh.php`,
  `views/partials/kdm-header|kdm-footer.blade.php`, `views/template-home.blade.php`, `views/partials/kdh/*`,
  `assets/kdm/`, `assets/kdh/`; 3 changed: `resources/functions.php`, `partials/header.blade.php`,
  `partials/footer.blade.php`). Home page 1830 and its ten translations: new `post_content`, template
  `views/template-home.blade.php`, `_thumbnail_id` 19688. New option `kdm_i18n` (autoload off): the theme's own
  translations of 66 new texts; not editable on the translation plugin's screen. Max Mega Menu inactive. The row
  under the header still comes from the four WordPress menus (walker in `app/kdm.php`, filters on
  `wp_nav_menu_args` / `pre_wp_nav_menu` for `menu_class` `page-nav`); header and footer links are set in
  `app/kdm.php`, not in wp-admin. `KDM_NEWSLETTER` (true on dev, the form sends nothing) and `KDM_PHONE_LOGO`
  (`compact`) are constants there.
- **WP Rocket lazy render skips anything that contains an SVG `<use>`** (`LazyRenderContent/Frontend/Processor/
  Dom.php`, `getElementsByTagName('use')->length > 0` → `continue`, no descent). The new footer's fox has one and
  the footer sits in `div.wrapper`, so no element of any page gets `data-rocket-location-hash` any more (0 on 7
  cached dev pages; www's `/about-us/` has 4 `data-wpr-lazyrender` today). Header safe; lazy rendering of lower
  sections is off site-wide as a side effect. The theme's `rocket_lrc_exclusions` list (`kdm-head`, `kdm-scrim`,
  `kdm-fam`, `kdm-foot`, `kdh-hero`) does not cover `section.page-nav-section` (the row; `kdm-fam` is a `<nav>`,
  never hashed) nor `.kdh-dock`; reported to the build session. `wp_rocket_no_licence` is 0 on www and dev.
  **Fixed 01:57 UTC, re-checked:** `page-nav-section` is on the list. WP Rocket marks three levels only
  (`rocket_lrc_depth` 2 in `Processor/HelperTrait.php`: body's children, their children, and theirs = `div.wrapper`,
  `div.page`, and the page's top blocks). So on this theme only direct children of `div.page` can be marked: header,
  scrim, row section, the page's sections, footer, and also the five `div.modal` pop-ups and the cookie banner
  `div.kdc-b` (both older than this build). The home page is one block `div.kdh` at the top; its hero and phone dock
  lie deeper and cannot be marked, so the list entries `kdh-hero` and `kdh-dock` match nothing.
- **"Clear cache" in WP Rocket renews `minify_css_key` and `minify_js_key`** inside `wp_rocket_settings`, so that
  option's checksum changes with every cache clear; it is not a settings change. Compare options key by key with
  ops `redesign-dev-2026-12/tools/orchestrator/optkeys.py` (prints key names only).
- **Minified copies go stale again after each theme edit:** dev's `cache/min/1/…/kdm.css` and `kdm.js` dated
  23:45 UTC served a row without phone pinning while `?nc=` showed it pinned. Plain addresses are only right after
  a cache clear that follows the last edit. The deploy empties www's cache folders.
- **Older faults seen, not from the build:** `assets/kenmore/js/scripts.js:467` (smooth scroll on every
  `a[href^="#"]`) throws when the target does not exist, e.g. on "Cookie settings" (`#cookie-settings`); the banner
  still opens; same code on www. Escape does not close the contact pop-up. dev's error log fills with warnings
  from five old Blade templates (`template-solutions`, `template.menu.hero`, `template.menu-api`,
  `template.no.menu.page`, `partials/cta`) and `Controllers/FrontPage.php:24` whenever a page is built uncached.
  "Additional CSS" (post 2166, `custom_css`, 32 KB, printed inline on every page) still holds the Max Mega Menu
  rules. dev prints no canonical and `noindex, nofollow` (dev setting; www keeps `blog_public` on deploy).
- **Yoast's record of the home pages** (`wp_yoast_indexable`): og image source `first-content-image`,
  `home-agentic-night.png`, on www and on dev after the build's undo rehearsal; with `_thumbnail_id` 19688 the next
  save turns it into the featured image, the same picture.

### Second hand-back of the redesign build and its SEO check (2026-12-22, 14:48–15:04 UTC)

- **On dev since the first check** (build session, Alex's orders; ops `wordpress/redesign-dev-2026-12/CHANGES.md`): fox wink
  on every load; phone dock hidden from the closing section down; `template-forex-crm.blade.php` (Forex CRM 421 and Prop
  Firm CRM 5115 with translations) prints the home page's platform card, h2 "Connects to the Trading Platforms You Already
  Have", the old sentence and gallery gone; `auhfc_settings_sitewide` footer box emptied (it held the dev stand-in for
  Chatwoot); `app/consent.php` banner text without the chat, translations in `kdm_i18n`; developers section with three
  tabs. dev = build in 54 files; www unchanged against the `before` fingerprints (third time).
- **Chatwoot does not leave www through the deploy.** The deploy saves and puts back www's own `head`, `body` and `footer`
  keys of `auhfc_settings_sitewide` (`deploy-dev-to-live.sh` lines 409, 528–610; the refresh record itself is root-only and
  was not read). www's page still has `chatwootSDK.run` and its real tag manager id while dev has `GTM-DEVTEST1`. To
  remove the chat on www the footer box has to be emptied on www itself after the deploy (wp-admin, Tools → Head &
  Footer Code), then a cache clear. Told Alex.
- **Home page SEO facts:** title and description of page 1830 are stored in `_yoast_wpseo_title` and
  `_yoast_wpseo_metadesc`, so they do not follow the page text; og:image comes from the featured image 19688
  (`home-agentic-night.png`, no longer shown on the page). Most of the new page's text is printed by the theme, so Yoast's
  content lights judge `post_content` only. `agent-guide.md`, `features.md` and `llms.txt` are hand-kept files and do not
  read `post_content`; `agent-guide.md` still lists xOpenHub.
- **Search Console before-numbers** (90 days to 2026-12-19): `/` 106 clicks, 1,277 impressions (brand queries);
  `/forex-solutions/forex-crm/` 19 and 12,822; `/prop-firm-solutions/prop-firm-crm/` 14 and 4,928. Full lists: ops
  `wordpress/redesign-dev-2026-12/reports/seo-check/gsc.txt`.
- **How the check was run:** pages saved once with curl (www plain, dev plain, dev `?nc=`), then the claude-seo plugin's
  `page_checks.py --file <html> --base-url <url> --headers-json <file>` on the saved copies (no extra requests), own
  comparison scripts in `tools/orchestrator/seo_*.py`, `gsc_query.py --domain kenmoredesign.com --days 90 --limit 25000
  --dimensions query,page --json` filtered by page locally, and a Playwright loading test. The plugin runs from the
  orchestrator session as `~/.claude/plugins/cache/agricidaniel-claude-seo/claude-seo/2.7.1/scripts/claude-seo run <script>`.
  Google's tools cannot reach dev (password, noindex).

### Redesign finished on dev; sessions closed; not deployed (2026-12-22, 21:30 UTC)

- Alex: "we are done with site updates". State on dev (ops `wordpress/redesign-dev-2026-12/HANDBACK.md` section 8,
  `reports/final-check-2026-12-22.md`): 57 built files (50 new, 7 changed against www; new since the SEO check:
  `views/page.blade.php`, `views/template-contacts.blade.php`, `assets/kdm/kdm-pages.css`), 11 home pages with body
  links to the two CRM pages, platform sentence without xOpenHub in `template-forex-crm.blade.php` and in the
  SoftwareApplication data, `data-nosnippet` on the eight drawn screens, contact and demo layout, 48 translated SEO
  titles and 2 descriptions, post_title of the Russian demo page 11001, 62 Russian button fields (`pre_footer_link`,
  `pre_footer_link_text`, `button_left`, `link`, `link_cta`, `timeline_5_button_left`) saying "Заказать демо",
  `_kt_source_hash` of 1830 set by hand to the new English text.
- www unchanged against the `before` fingerprints at 20:45 UTC (fourth comparison). www still the old design at 20:26 UTC.
- The translations of the home page were patched by hand for the two links (not by kenmore-translate). A page
  translation job on a home page would send the whole page again and can bring older wording back.
- `apply-dev.sh` and `revert-dev.sh` take 8 to 10 minutes each (one connection per item): run in the background, one
  after the other. The rehearsal of 2026-12-22 20:1x–20:39 UTC took dev back to the `before` state and forward again.
- Forms: every field, hidden value and the Calendly address on contact and demo in 11 languages equal www
  (`tools/orchestrator/forms_cmp.py`, hidden `form_time` differs by load and is masked). The Calendly widget needs
  about 9 s in a test browser before its size can be measured; a picture taken earlier shows only a loading mark.
- Spanish demo buttons outside the top bar and home page were not scanned. `kdm_i18n` holds two unused texts of the
  removed pause button. Nine translated titles are over 70 characters.
- For the deploy: fingerprints of www first; the deploy replaces www's database with dev's, so the field changes
  travel; afterwards the footer box of Head & Footer Code on www (Chatwoot) has to be emptied by hand and the cache
  cleared; checks in `HANDBACK.md` section 7 and `reports/seo-check-2026-12-22.md` section E.

### Spam wave on www's lead forms (read 2026-12-24, 09:10 UTC; counts only)

- `leadlog_kenmore_sage`: 48 leads made in October (from the 9th), 58 in November, 170 in December to the 24th 09:00
  UTC. Normal days 1 to 6; **2026-12-23: 80, 2026-12-24: 25 by 09:00.** The wave started 2026-12-23 in the 12:00 UTC
  hour: 106 submissions from 13 sender addresses (100 from addresses with five or more), 82 with a link in the
  message, browser-like user agents, 15 to 60 s between page load and send. Status `created` for 104; a SendPulse
  contact for 105. The form's hidden field (status `honeypot`) and its time field stop none of it.
- The handler refuses nothing on the server: all checks are in the browser (the new session's stage 1 report, ops
  `wordpress/forms-webdesign-2026-12/reports/stage-1.md`).
- Before the wave a link in the message was normal for about one lead in seven (13 of 106 in October and November).
- Payload fields of the lead log (names): firstname, lastname, email, phone, code, im, im_type, company, website,
  website_url, message, buyer_type, still_needs, form_context, form_time, form_elapsed, page_url, first_page,
  last_page, ip_city, ip_country, ip_timezone, _request. Count with `JSON_EXTRACT(payload,'$.field')`; never print rows.
- Protection is being built on dev by the direct session of 2026-12-24; it reaches www only with the deploy. Quick
  relief is Cloudflare's (Alex): block the sender addresses. Open decisions: `~/marketing/plans/form-spam.md`.

### Lead form protection on dev (Part 1 of forms-webdesign-2026-12, checked 2026-12-24 13:07–13:35 UTC; not deployed)

- New `sage/app/lead-guard.php` (420 lines) and changes in `app/actions.php`, `resources/assets/actions.js`,
  `partials/form.blade.php`, `kd-lead-form.css`, `functions.php`; one paragraph on the 11 privacy pages (502 and
  translations). Order of the server checks: fields (refused, visitor corrects) → under 3 s → one-time token
  (`admin-ajax.php?action=kd_form_token`, GET, HMAC with the nonce salt, 5 s to 2 h, single use through a transient)
  → last page on this site → Turnstile (`kd_ts`, keys as constants `KD_TURNSTILE_SITE_KEY` / `KD_TURNSTILE_SECRET_KEY`
  in each site's `wp-config.php`, put there by Alex) → company looks like a link. Stopped rows get the lead log
  statuses `held`, `refused`, `spam`; wp-admin › Held leads lists `held, refused, honeypot, too_fast, failed`.
- The form's HTML is unchanged; token and Turnstile are fetched by the script at submit, so nothing loads at page
  load. Phone or messenger is now required (Alex).
- Lead log tables `leadlog_kenmore_dev` and `leadlog_kenmore_sage` have the same columns (`status` varchar(20)); the
  table name is built from `DB_NAME`. The deploy does not touch them.
- Deploy facts read in `deploy-dev-to-live.sh`: `wp-config.php` is in `PRESERVE` and left out of the guard (lines 78,
  160); after the sync the script empties `wp-content/cache`, `uploads/cache` and `uploads/elementor/css` (642–645).
- Open points from my check (`reports/orchestrator-check-forms-2026-12-24.md`): Turnstile fails open on an unreadable
  answer or a wrong secret; no rule for repeat senders or links; the Held leads page has no pages and no size cap;
  two ways to lose a lead (failed log write; release click dying midway).
- A headless browser gets no Turnstile answer (the session saw code 600010), so automated tests cannot prove a pass;
  only a real test by a person does.

### Lead form protection repaired on dev (2026-12-24, 14:36 UTC; looked at 14:50–15:00 UTC; not deployed)

- The session changed three files again (`app/lead-guard.php` 7545b3c2…, `app/actions.php` 5c566057…,
  `resources/assets/actions.js` f9bb097e…); dev equals `forms-webdesign-2026-12/build/` (6 files), www still has the
  old files and no `lead-guard.php`. First build kept in the job's `backup/part1-first-build/`.
- Turnstile now: an answer of the wrong shape is held; an unreadable answer is asked twice, then held. Still let
  through on purpose: Cloudflare unreachable (two tries) and a wrong secret key, which sets option
  `kd_turnstile_key_bad` to the site's host and shows a warning on Held leads.
- Held leads: tabs `check` (held, failed, sending) and `spam` (refused, honeypot, too_fast, spam), 50 a page;
  new status `sending` while a lead is released (can be sent again after 2 minutes).
- Two switches in `lead-guard.php`, both `false` until Alex says yes: `KD_HOLD_REPEAT` (second message from one
  address within 24 hours is held) and `KD_HELD_EMAIL` (email that held leads wait).
- dev's Turnstile secret key is proven: the session's one test form with a made-up pass is lead log row 76, held.
  www's key is untested.
- `/var/log/nginx/dev-error.log`: no line since 14:29 UTC.
- www's lead log at 14:50 UTC: 126 leads since 2026-12-23 12:00 UTC from the same 13 addresses, 4 to 6 an hour.

### New forex web design page on dev: English built and checked (2026-12-24, 16:01–16:36 UTC; not deployed)

- Built by the worker session (job `~/ops/wordpress/forex-page-dev-2026-12`, third layer on dev). Post 3980: new
  template `views/template-forex-web-design.blade.php` (both `_wp_page_template` rows), text md5 7efc429b…; the
  words are the post's content, the drawings are partials in `resources/views/partials/fwd/` put in place of
  `<div data-fwd-part="…">`, attribute words sit in a hidden block of the content; code `app/fwd.php`, loaded by one
  entry `'fwd'` in the list in `resources/functions.php` (md5 09e8010d… → fd75d5cc…; that file also belongs to the
  forms layer). Style and script in `resources/assets/fwd/`. 29 new theme files.
- This theme prints `<head>` before it runs the page template, so a page's style sheet cannot be registered from
  the template; it needs an `app/` file.
- kenmore-translate 1.7.39, read by the worker in the code: a page job overwrites title, SEO title and description
  of the translation and copies `_wp_page_template` from English; it translates text runs only, never attributes.
- My check: www untouched; dev changes only as listed plus four revisions of 3980; search-facing tags of the 11
  versions equal the start; 43 other pages identical; forms equal www. `/var/log/nginx/dev-error.log`: only the old
  template's known warnings. The page calls `ticker.kenmorefx.net` every 5 seconds (Alex's ticker).
- Translations (ten, one job at a time) started after 16:36 UTC.

### New forex web design page on dev: ten translations done and checked (2026-12-24, 16:26–17:10 UTC; not deployed)

- Ten `kt_translate_post` jobs for 3980 (actions 377614–377623, fr es ru tr zh ko ja ar fa he), one at a time, each
  complete in 36–46 s, right the first time. The job copies `_wp_page_template`, so each translation switched to
  the new look when its job ended; title, SEO title, description and old fields were put back from the backup by
  the worker's `tools/own/translate.py` (job `~/ops/wordpress/forex-page-dev-2026-12`).
- On translated pages the plugin swaps its menu words anywhere in the page text; `app/fwd.php` puts an empty
  comment after the first letter of each word inside the drawings so they stay English.
- The plugin rewrites the page's links (`/demo/` and two plan pages, stored without host) to the language's page at
  output time.
- `data-nosnippet` is on the drawn sample screens and the ticker (10 places; on a `div` with `display: contents`
  around svg drawings, because Google honours it only on div, span and section).
- Demo buttons inside the page set to the top bar's wording in es, ru, tr, he (17:02 UTC); `tools/own/labels.json`
  keeps them after a later run.
- My final check: www untouched; dev = build (28 files) + 11 pages + `_kt_source_hash` of 3980 + four revisions;
  search-facing tags of the 11 versions equal the start (H1 of eight translations now fully translated); 33 other
  pages identical; forms equal www (2,607 values); no job pending, `kt_auto` 1; error log: only old-template
  warnings. Open with Alex: a Japanese sentence, three style points, fact check, iPhone and Safari, dev's cache.
- WP Rocket on dev served the minified `fwd.css` from before a change until the cache is cleared (seen by the
  worker); the deploy needs the same clearing.

- **2026-12-25, about 01:00 UTC: deploy dev to www by Alex** (redesign of home page, menus, footer, contact and demo
  pages; forms protection with Turnstile and the "Held leads" page; forex and prop firm web design pages in 11
  languages; new favicons through `app/site-icons.php` and `resources/assets/kdi/`, with `favicon.ico` and
  `apple-touch-icon.png` in the web root; five share images; agent guide 1.5). The first `--run` stopped at the guard:
  www had 7 posts and 2 term links fewer than the record, because WordPress had emptied its trash after 30 days (pages
  19999 and 20000 of 2026-11-12, with revisions; the same on dev). **A trashed post on www trips the guard 30 days
  later**: check the trash before a deploy, or expect `--refresh-record`. Alex ran `--refresh-record`, then `--run`.
  Afterwards he emptied the Chatwoot script from Tools > Head & Footer Code > site-wide FOOTER box on www (the deploy
  keeps www's own three boxes of that plugin; it is under Tools, not Settings). The option `kd_calendly_webhook_log`,
  which existed only on www, went with the deploy. Check of www: ops `wordpress/deploy-2026-12-25/README.md`.
- **2026-12-25, evening: second deploy dev to www by Alex** (the four plan download pages in 11 languages, template
  `template-plan-download.blade.php` with `app/kpl.php` and `resources/assets/kpl/`; the page count out of the plan
  links on the two web design pages; four share pictures as media items 20709 to 20712; the pop-up sentence "…email
  you the plan." in the shared footer). Alex said so on 2026-12-26 ("business plans done and deployed"); www's
  folder `kdsites/site` carries the date 2026-12-25 20:20 UTC; the deploy's log was not read. Check on 2026-12-26,
  13:09 to 13:15 UTC, read-only: six pages from www (200, the fox's line, own share picture under www's address, new
  pop-up sentence, `index, follow`), `blog_public` 1, and the fingerprint `after-deploy-plans` in ops
  `wordpress/forex-page-dev-2026-12/baseline/`: www and dev equal in 17,633 theme and plugin files, posts, post data
  and terms; options differ in the usual settings only (licence, `active_plugins`, `auhfc_settings_sitewide`,
  `blog_public`, `cron`, `dupli_opt_expire_*`, `fs_accounts`, `fs_active_plugins`, `rewrite_rules`,
  `wp_rocket_last_base_url`, `wp_rocket_settings`, `wpseo`). Not checked: the SendPulse emails that deliver the PDFs.
- The deploy's record of www (`/var/backups/kenmore-ops/kdsites/refresh-record-*`) is not readable for `claude`; the
  guard's own counts can be reproduced read-only with its SQL (`guard_sql` in `kdsites/deploy-dev-to-live.sh`) through
  `wp site db query`.
- dev's web root itself (`www-data:www-data 2755`) is not writable for `claude`: a new file at its top level needs
  Alex (`sudo install -o www-data -g www-data -m 664 <file> /var/www/html/kdsites/dev/`). Existing files there that
  `claude` owns or that are group-writable (`llms.txt`) can be overwritten.
