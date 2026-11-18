# Privacy and data

Thieves Map does not require an account to submit a report. Reports and their notes are public. “Anonymous” means that the app does not ask for an account or publish a submitter's name; it does not mean that a report contains no potentially identifying information.

## Report locations and notes

Reports store coordinates, event date and time, category, an abuse-prevention hash, and an optional note. New coordinates are rounded before being stored. The map also displays a circle of about 150 metres around the public point to communicate that the location is approximate.

This is a reduction in precision, not a guarantee of anonymity. Older records may still contain their original exact coordinates in the database; existing rows are not rewritten automatically. Past exports, logs, backups, notes, caches, and external geocoding services may also contain information that the map no longer displays. Notes are public and are not automatically screened. Do not enter exact street numbers, names, license plates, personal details, or security measures.

## Abuse prevention and confirmations

The service stores a salted hash derived from the network address for report rate limits and community confirmations; it does not need the raw address as the report identity. The hash is not an account or a verified identity. IP changes, shared networks, and proxy configuration can affect how submissions and confirmations are counted. Confirmation records contain the report ID, the network hash, and a timestamp. They are used to limit repeat confirmations and count confirmations; two confirmations display a community-confirmed label, not an official verification.

## Push notifications

Push is optional. When enabled, the database stores the browser push subscription (endpoint and encryption keys), the subscriber's chosen coordinates and radius, and their language. Disable notifications from the browser/app to remove the subscription. The push service and browser are third parties involved in delivery.

## Where data is stored

- Local development and Docker use a persistent local SQLite file or Docker volume.
- Vercel's local filesystem is not persistent. A Vercel deployment should use the configured Turso/libSQL database.
- The application does not synchronize data between SQLite databases or between Turso databases/branches.
- A deployment-specific Turso branch is a separate database target. Production should consistently use the intended persistent production database endpoint; otherwise reports can appear to disappear when deployments point to different branches.

See the [README](https://github.com/marcodefelice/thieves-map#readme) for database configuration and backup guidance. Treat database tokens, `IP_HASH_SALT`, and VAPID private keys as secrets.
