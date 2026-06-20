# nizam-screener

Encrypted screener database artifacts for the **Nizam** app.

Each release asset `screener_<version>.db.enc` is AES-256-CBC encrypted (IV-prefixed) and
decrypted in-app with the build-time `SCREENER_DB_KEY`. The plaintext SQLite is useless
without that key, so public hosting is safe.

The app downloads `releases/latest/download/screener_<version>.db.enc` and the version is
driven by the Firebase Remote Config key `screener_db_version`.
