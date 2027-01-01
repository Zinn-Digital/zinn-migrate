=== Zinn® Migrate ===
Contributors: zinndigital
Plugin URI: https://zinndigital.com/wordpress-plugins/zinn-migrate
Author: Neil Lock — CEO, Zinn Digital® Ltd
Author URI: https://zinndigital.com
Tags: migration, export, backup, transfer, move
Requires at least: 6.6
Tested up to: 7.2
Requires PHP: 8.2
Stable tag: 1.2.20
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Package the WordPress site you are leaving — files and database — into one archive, and hand Zinn Digital® a single link to pull it across.

== Description ==

**Read this first: you probably do not need this plugin.**

If your current host gives you FTP, SSH, cPanel, Plesk or DirectAdmin, put those details into the migration form on Zinn® instead. We connect to your host directly, copy the site across, and install nothing on your server at all — no migration plugin, no backup plugin, nothing. That is faster, it leaves no trace behind, and it is what nearly every migration uses.

This plugin is for the sites that cannot do that.

Some hosts hand you a WordPress login and nothing else: no FTP account, no shell, a control panel with its API switched off, or every port firewalled. If Zinn®'s checker tells you it could not reach your host on any of the usual ways in, this is the way through.

= What it does =

1. Install it on the site you are **leaving**.
2. Open **Tools → Move to Zinn®** and press **Build the package**.
3. It writes your files and a copy of your database into one archive, a few hundred files at a time, so it works on hosts that cut long requests off.
4. When it finishes you get a private link. Paste that into your migration on Zinn®, choosing *An archive of an existing site* as the source.

= Built for slow, small, locked-down hosting =

The hosts that need this plugin are the ones with a thirty-second execution limit, 128 MB of memory, `exec` disabled and no `mysqldump`. So the export never depends on a single long request: every step is bounded and resumable, the database is read through WordPress itself rather than through a command-line tool, and rows are streamed to disk instead of being held in memory.

It also checks how much free disk space there is **before** it writes anything, and says so plainly when the server will not tell it. A server that runs out of space part way through an export does not fail politely — it takes the site down.

= Treat the link like a password =

The link is a long random address inside your own uploads folder, and the folder cannot be listed. But anyone who has the link can download your whole site, database included. Do not paste it anywhere public.

The plugin deletes the package automatically 24 hours after it was built, and there is a **Delete the package now** button on the same screen. Use it as soon as your migration is done, then remove the plugin.

= What it deliberately cannot do =

* **It cannot restore.** It only ever writes an archive; it never puts one back.
* **It cannot package a broken site.** This is PHP running inside the site it is copying, so the site has to load. A site that is down needs SSH or our managed migration service.
* **It opens no route.** Nothing here registers a REST endpoint or accepts an inbound request. Zinn® cannot ring your site — you press a button, and you carry the link to us.

= Source code =

The complete source is public at https://github.com/Zinn-Digital/zinn-migrate

== Installation ==

1. Install and activate the plugin on the site you are moving **away from**.
2. Go to **Tools → Move to Zinn®**.
3. Check the disk-space line, then press **Build the package**.
4. Copy the link it gives you and paste it into your Zinn® migration.
5. Press **Delete the package now** when the migration has finished, then delete the plugin.

== Frequently Asked Questions ==

= Do I need a Zinn® account to use this? =

To migrate, yes — the link is only useful to a migration on Zinn®. The plugin itself needs no account, no API key and no pairing, which is why it works on a site that has never heard of us.

= Where is the package stored? =

Inside your own `wp-content/uploads` folder, in a directory with 32 random characters in its name, containing files that stop it being listed. It never leaves your server until you share the link.

= Does it send anything to Zinn® on its own? =

No. It writes a file and shows you a URL. Nothing is transmitted anywhere by the plugin.

= My host has no ZipArchive. What now? =

The plugin will tell you so instead of failing part way. In that case use the migration form on Zinn® with FTP or SSH details, or ask us about a managed migration.

= Will this work on a very large site? =

It builds in small steps, so size is a question of time and disk space rather than of timeouts. If the site is larger than the free space on the server, the screen tells you before you start.

== Changelog ==

= 1.2.20 =
* The Zinn® Deploy line in our product list says what is free: your first app.

= 1.2.19 =
* Translation template refreshed for the 1.2.18 changes.

= 1.2.18 =
* A package build that loses its database export part-way now stops with an error instead of finishing without your database.

= 1.2.17 =
* The AI visibility link in the Zinn® panel now goes straight to its page.

= 1.2.16 =
* The Zinn® panel lists our other products (SEO Autopilot, AI visibility, RankLume, Zinn® Campaigns, Zinn® Social, Zinn® Deploy, cloud servers, domains, Best Launch Directories) and the Zinn Hub® offer is named for the page it opens: buy and sell websites.

= 1.2.15 =
* The marketplace offer in the Zinn® panel now opens Zinn Hub®, where the marketplace lives.

= 1.2.14 =
* Tested up to WordPress 7.2.

= 1.2.13 =
* European Portuguese (pt_PT) translation (ANS-259).

= 1.2.12 =
* The readme links the plugin's public source repository.

= 1.2.11 =
* Shows the Zinn® Pro Membership offer in the plugin's Zinn® panel.

= 1.2.10 =
* Fix: the package link is https:// whenever you build it over HTTPS, so a site whose address setting still says http:// no longer hands the importer a redirect instead of the package.

= 1.2.9 =
* Fix: no longer crashes on hosts that disable PHP functions such as disk_free_space, getmypid, ignore_user_abort, gzopen or stream_socket_client; each call is checked first and falls back safely.

= 1.2.8 =
* Fix: when a build step fails, the screen shows the error and stops; it no longer presses Continue again every second. Press Continue to retry, or Cancel and build again.
* Security: the package folder is protected with index.html, .htaccess and web.config only; no PHP file is ever written into your uploads folder, so security scanners no longer flag it.

= 1.2.7 =
* Security hardening: a database value of any size, with any quotes, backslashes or semicolons, can never turn into SQL when a backup is restored, whatever the server's SQL mode; a restore never runs server-wide or account settings from a backup file.

= 1.2.6 =
* Fix: a file the site cannot read is now left out instead of making a whole step of the package fail silently; a step whose archive cannot be written now stops with an error instead of reporting the package complete.

= 1.2.5 =
* The Zinn® panel now appears only on this plugin's own screens, never on the WordPress dashboard (WordPress.org guideline 11).

= 1.2.4 =
* Translations follow each language's WordPress.org translation team style guide: its quotation marks, spacing before punctuation, apostrophes and ellipsis, and the forms of address it uses.

= 1.2.3 =
* Japanese follows the WordPress.org Japanese team's style guide: a half-width space around Latin text, half-width colons and question marks.

= 1.2.2 =
* New: two wp-config.php switches for the Zinn Digital® panel. define( 'ZINN_MIGRATE_PROMO', false ); removes the panel (dashboard widget, settings block and footer), and define( 'ZINN_MIGRATE_PROMO_HOSTING_URL', 'https://…' ); points its hosting offer at another https address.

= 1.2.1 =
* Every bundled translation is redone with the current Google model: each locale in its own script (Serbian in Cyrillic), in the register its WordPress translation team uses, with the original spacing, placeholders and entities preserved.

= 1.2.0 =
* Smaller download: the editable translation sources (.po) are no longer shipped; WordPress only ever loads the compiled .mo and .l10n.php files, which are unchanged.

= 1.1.0 =
* Updates install whenever you click Update, even months later: the download link is fetched fresh at install time instead of expiring in WordPress's saved update data.

= 1.0.7 =
* Translations: a word written in the wrong alphabet (for example a Korean word inside a Malayalam sentence, or an Urdu word ending a Punjabi one) is corrected in every language that had one. Each affected string was translated again and checked.

= 1.0.6 =
* Tested up to: 7.1 — the major version only, as WordPress.org's Plugin Check requires (7.1.1 was refused as invalid_tested_upto_minor).

= 1.0.5 =
* Tested up to WordPress 7.1.1.

= 1.0.4 =
* Maintenance release: the admin panel code this plugin shares with the other Zinn® plugins gained a layout fix for Zinn® Cache Engine. Nothing changes on this plugin's own screens.

= 1.0.3 =
* The screen's script is now enqueued through WordPress rather than printed into the page, so it works on a site whose security policy forbids inline code.

= 1.0.2 =
* Fix: a percent sign in the database — in your permalink settings, a post or a page — is now exported as a percent sign. Earlier packages replaced it with a long code, which broke post links after the move. Build a new package with this version.

= 1.0.1 =
* Translations: every string this plugin's admin shows is now translated in every bundled language. A few strings the machine translator refused were shipping in English; they are now translated by hand.
* Exports now bind table names as identifiers in their SQL rather than writing them into the statement.

= 1.0.0 =
* First release. Bounded, resumable packaging of files and database; disk-headroom check before anything is written; automatic deletion after 24 hours.
