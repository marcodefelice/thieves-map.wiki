# Privacy and data

Thieves Map does not require an account to submit a report. No account does not mean that report contents are private: map reports are public.

## Report data

The service stores the report's coordinates, event date and time, category, and optional note. Coordinates can identify a precise place. Do not submit a home address or personal details in a note unless you intend them to be public.

To limit abuse, the service stores a salted hash of the submitter's IP address. It does not need the raw IP address for report-rate checks. Reports are not verified, and the application does not currently provide an in-map appeal or removal workflow; concerns can be raised through the public [GitHub issue tracker](https://github.com/marcodefelice/thieves-map/issues), without including private details.

## Push notifications

Push is optional. When enabled, the database stores the browser push subscription (endpoint and encryption keys), the subscriber's chosen coordinates and radius, and their language. Disable notifications from the browser/app to remove the subscription. The push service and browser are third parties involved in delivery.

## Where data is stored

- Local development and Docker use a persistent local SQLite file or Docker volume.
- Vercel's local filesystem is not persistent. A Vercel deployment should use the configured Turso/libSQL database.
- The application does not synchronize data between SQLite databases or between Turso databases/branches.
- A deployment-specific Turso branch is a separate database target. Production should consistently use the intended persistent production database endpoint; otherwise reports can appear to disappear when deployments point to different branches.

See the [README](https://github.com/marcodefelice/thieves-map#readme) for database configuration and backup guidance. Treat database tokens and VAPID private keys as secrets.
