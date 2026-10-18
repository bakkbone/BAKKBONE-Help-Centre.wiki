# Upgrading and Backups

## Upgrading

1. **Back up** (below).
2. Upload the new release over the old files, **keeping `config/` and `storage/`**.
   - Uploading `addons/` and `custom/` is safe: a release only contains the example add-on and README files there, so your own files aren't touched.
3. Open the site. Then, automatically:
   - if the release pins newer library versions, they're downloaded and checksum-verified;
   - database changes are applied on the first request.

To apply database changes yourself, run `php bin/upgrade.php` or use **Admin → System → Check / apply database upgrades**.

Schema changes only ever **add** tables and columns; nothing is dropped. If an automatic upgrade fails, the reason appears in a banner in the admin panel and in **Admin → System log**.

### After upgrading

- If you override templates in `custom/templates/`, compare them with the new originals.
- Check **Admin → Add-ons** for add-ons that can no longer load (their `requires` aren't met).

## Backups

Back up three things:

| What | Why |
|---|---|
| The database | Tickets, users, settings, everything else |
| `config/config.php` | Database credentials and `app_key` – without the key, stored secrets can't be decrypted |
| `storage/attachments/` | Attachment files (or under `storage_path` if you moved it) |

`storage/cache`, `storage/sessions`, `storage/logs` and `storage/lib` don't need backing up.

### Example (MySQL)

```bash
#!/bin/sh
set -e
D=$(date +%F)
mysqldump --single-transaction helpcentre | gzip > /backups/helpcentre-$D.sql.gz
tar czf /backups/helpcentre-files-$D.tar.gz -C /var/www/BAKKBONE-Help-Centre config/config.php storage/attachments
```

For SQLite, copy the database file while cron isn't running (or use `sqlite3 helpcentre.sqlite ".backup backup.sqlite"`).

### Restoring

1. Upload the same (or newer) release.
2. Restore `config/config.php`, `storage/attachments/` and the database.
3. Update `base_url` in `config/config.php` if the address changed.
4. Set up cron on the new server.

## Moving servers

Restoring a backup by hand works, but the built-in copy is easier and handles changed URLs and secret re-encryption for you – see [[Copying a Help Desk]].
