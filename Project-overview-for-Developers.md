If you're interested in contributing to FRC Krawler, this is the place to start!

# Project status
The current version of the project in the Play Store is [v3.3.9](https://github.com/frc2052/FRC-Krawler/releases/tag/v3.3.9(53)). The `main` branch represents a not-yet-released complete overhaul of the app. This rewrite brings the project up to modern Android development standards, such as leveraging Jetpack Compose, Kotlin, a modern screen architecture, and more.

# Getting started with Android
Google has a number of excellent tutorials for getting started with Android development at https://developer.android.com/get-started/overview. 
Most tutorials will leverage Kotlin & Jetpack Compose. If you see tutorials that use Java or the older "Views" UI framework, you may want to skip over those as they may be out of date and no longer relevant.

# Project overview
FRC Krawler is primarily intended to operate using a client-server model where one Android device acts as a server and multiple other devices connect as clients.

Users must first configure a server device with:
 * At least one "game", typically representing an FRC Game such as Crescendo
 * At least one "event", such as an FRC regional event
 * At least one "metric set", such as a set of match metrics or a set of pit metrics

## Metrics
The app supports a variety of different types of metrics, such as sliders, text fields, boolean toggles, and checkboxes.
Users define metrics in "sets" so teams can configure different sets of metrics for pit scouting vs. match scouting for example.

When a scout inputs data for a particular metric, this is stored as a "metric datum". 

## Data sync
Client devices or "scouts" store their data locally, and must periodically sync with the server. A sync will both send the scout's data back to the server and fetch the latest metric sets from the server to ensure that the scout device is collecting the right metrics.

Data sync happens over Bluetooth. A sync involves a series of paired `SyncOperation`s where one device sends data and the other receives data. The operations in order are:

1. Connect handshake (the client performs `SendConnectHandshake`, the server performs `ReceiveConnectHandshake`) to ensure both devices are using compatible versions of the app.
2. The server sends its configuration (games, metrics, events, teams) in `SendServerConfiguration`, the scout receives those in `ReceiverServerConfiguration`.
3. The client sends any stored data in `SendMetricData` and the server collects that data in `ReceiveMetricData`.

## Data storage
One of the best ways to understand how data is stored is to run the app, set up a sample game, events, and metrics, save some scouting data, then inspect the `frckrawler.db` using Android Studio's built-in App Inspection tools.

Here's a high level overview of the database tables:
![frckrawler-database](https://github.com/user-attachments/assets/a6d338f8-48af-4be8-85a3-4f4dcf820aa7)

### Reserved IDs
Some IDs in the database are reserved to facilitate data sync.
* `Game` ID 1 is reserved to store the current game when remote scouting
* `Event` ID 1 is reserved for the current event when remote scouting
* `MetricSet` ID 1 is reserved for match metrics when remote scouting; ID 2 is reserved for pit metrics

# Backwards compatibility
Because we store data locally in a SQLite Database, backwards compatibility is extremely important.
We must ensure that when we change data models in the database, we provide migrations that allow users to keep their data when the underlying schema changes.

Note that we also have a set of "legacy" database migrations (see https://github.com/frc2052/FRC-Krawler/blob/main/app/src/main/java/com/team2052/frckrawler/data/local/migration/LegacyDatabaseMigration.kt) that supports migrating from 3.x app versions to 4.x app versions. Prior to version 4.0 we did **not** use the Room library for managing our database, so this represented a very large change to how we manage data.