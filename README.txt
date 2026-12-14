# Event Hub — CS 499 Milestone Four

**Rhys Rathbun — Database enhancement — December 6, 2026**

This package includes the earlier Event Hub version and the updated Android app with its Spring Boot/PostgreSQL backend. The updated version uses accounts to keep events separate and has individual updates for notes and reminder preferences.

## Start here

Extract the ZIP before opening either project. Run the PostgreSQL database and backend on the same computer as Android Studio. Keep the backend running while testing the app. No database accounts, app accounts, passwords, or existing event data are bundled.

| Included item | Purpose |
| --- | --- |
| `original/CS-499_MilestoneTwo_RhysRathbun.zip` | Preserved earlier project for comparison; extract separately if needed. |
| `enhanced/EventHub/` | Enhanced Android project to open in Android Studio. |
| `enhanced/eventhub-api/` | Backend source, Maven wrapper, and Flyway schema migration. |
| `evidence/android/` | Selected emulator screenshots and descriptions in `CAPTIONS.txt`. |
| `SOURCE_MANIFEST.json` | SHA-256 hashes of the enhanced source files. |
| `README.md` and `README.txt` | This setup and testing guide in two readable formats. |

The narrative is supplied separately as a Word document. Generated builds, IDE caches, Git metadata, and the developer's `local.properties` are excluded from the enhanced code. Android Studio creates the local SDK configuration when you open the project.

## 1. Prerequisites

Here are the tools and versions used for this project:

- Java 21 for the backend, Spring Boot 4.2.0, and the included Maven wrapper. You do not need to install Maven separately.
- PostgreSQL 18; the development screenshots show PostgreSQL 18.7. The configured database port is 5432.
- Android Studio with support for Android Gradle Plugin 9.0.1 and Android SDK 36.1. The included Gradle wrapper specifies 9.2.1. Use Android Studio's compatible embedded Gradle JDK; Android source compatibility is Java 11, which is not a requirement to run Gradle with JDK 11.
- An Android emulator. Testing used Medium Phone API 36.1; the app declares minimum API 28.
- Internet access for the initial dependency downloads and SDK installation.
- Optional: Postman for directly checking API responses and ownership protection.

These are the versions used in the submitted setup. I have not tested other combinations.

## 2. Create the PostgreSQL role and database

Start PostgreSQL. In pgAdmin's Query Tool, connect as a database administrator to the maintenance database, usually `postgres`.

Execute the following statements **one at a time**, with autocommit enabled. `CREATE DATABASE` cannot run inside a transaction. Replace the example password with a password of your choice; use the same password in the backend environment variable below.

```sql
CREATE ROLE eventhub_app WITH LOGIN PASSWORD 'ReplaceWithYourLocalDbPassword';
```

```sql
CREATE DATABASE eventhub OWNER eventhub_app;
```

If that role or database already exists, use your existing development setup or inspect it before proceeding. Do not drop an existing database to run this submission.

The application connects to `jdbc:postgresql://localhost:5432/eventhub` as `eventhub_app`. A fresh database owned by that role allows Flyway to create the tables in the `public` schema. For a pre-existing database with different schema permissions, grant the application role the needed schema access or use a fresh, dedicated development database.

**Do not create the application tables manually.** On startup, Flyway applies `src/main/resources/db/migration/V1__create_eventhub_tables.sql`. It creates `app_users`, `events`, their constraints, and indexes. Do not edit V1 after it has been applied to a database.

## 3. Start the backend

Open PowerShell in the extracted `enhanced/eventhub-api` folder. Confirm that `java -version` reports Java 21. Set the database password in that same terminal, then start the service:

```powershell
$env:EVENTHUB_DB_PASSWORD = 'ReplaceWithYourLocalDbPassword'
.\mvnw.cmd spring-boot:run
```

The password here is for the PostgreSQL role, not an Event Hub login. It is read by `application.properties`; no password needs to be saved in that file. The environment variable applies to this terminal and its child processes. Set it again if you start from another terminal.

Wait for startup to complete on port **8080**. In Postman or a browser, request:

```text
http://localhost:8080/api/auth/csrf
```

Expected result: HTTP **200** and JSON containing `headerName` and `token`. This checks that the API is reachable; it does not log in a user. A request to `/api/auth/me` before login should return **401**.

Keep this terminal running. Use Ctrl+C when you are finished testing. If your PostgreSQL port or database name differs, adjust the connection URL in the extracted backend's `application.properties` accordingly.

## 4. Run the Android app

1. In Android Studio, open **`enhanced/EventHub`**, the folder containing `settings.gradle`. Do not open only `app` or the backend folder.
2. Allow Gradle sync to finish. Install the SDK components Android Studio requests for the configured compile SDK.
3. Select the `app` run configuration and an Android emulator, then run the **debug** build.
4. Keep the backend running on the host computer.
5. Choose **Create Account**, enter a new username and matching password, and then log in.

Usernames must contain 3–50 letters, digits, or underscores. Passwords must contain 8–72 characters and no more than 72 UTF-8 bytes. A simple ASCII password of at least eight characters is suitable for a disposable test account. There are no preloaded demo credentials; accounts shown in screenshots belonged to the development database.

`ApiConfig.java` uses `http://10.0.2.2:8080`. In the Android emulator, this reaches the host computer. Do not replace it with `localhost`, which would refer to the emulator itself. The `app/src/debug/AndroidManifest.xml` file permits local HTTP traffic for the debug build. A physical phone requires a different network configuration and is not part of this guide's tested setup.

App accounts and events are stored in PostgreSQL. Data from an earlier local SQLite installation is not migrated. The old `DatabaseHelper.java` remains as legacy reference; current screens do not instantiate it. It does not need to be configured for these tests.

## 5. Suggested Android test sequence

Use a new account and one disposable event. Allow each save to finish before navigating away.

| Test | Action | Expected result |
| --- | --- | --- |
| Registration validation | Enter different password and confirmation values. | The form reports that the passwords do not match. |
| Registration and login | Correct the values, create the account, then log in. | Registration returns to login; successful login opens the dashboard. |
| Empty account | Open My Events and Notification Settings. | No events appear for the new account. |
| Create and read | Add `Professor test`, date `2027-02-26`, time `09:00`, location `Study Room`; choose No thanks for the reminder preference. | The event appears in My Events and its details show the entered values. Use a later valid date if preferred. |
| Notes | Open Event Notes, enter `First line` and a second line, save, then reopen. | Saved text is displayed. The evidence demonstrates saved-note read-back; this additional multiline input is a suggested check. |
| Edit without losing notes | Change the name to `Professor test updated`, time to `10:00`, and location to `Library`. Reopen Event Notes. | Updated details appear and the note remains. |
| Reminder on | In Notification Settings, turn the event's reminder on. Leave and reopen the screen, then inspect Event Details. | The saved switch is on and Event Details says Enabled. |
| Reminder off | Turn it off, then open Event Details again. | Event Details says Disabled. |
| Persistence | Before deletion, stop and restart the backend, force-stop and reopen the Android app, log in with the same account, and open the event. | The stored event, notes, and reminder value remain. Existing sessions may expire on restart. |
| Delete | Open the event, select Delete, and confirm. | The app reports Event deleted and the event no longer appears. |

The dates use `YYYY-MM-DD`; times use 24-hour `HH:mm` or `HH:mm:ss`. An event name is required and limited to 150 characters. Location is limited to 255 characters; notes are limited to 20,000 characters. Saving an empty notes value clears the notes.

There is currently no Android logout button. To return to login for a separate app session, use the emulator's Android Settings → Apps → Event Hub → Force stop, then reopen the app. Closing a screen or pressing Back is not equivalent to logging out. Use the backend logout endpoint below when testing server-side logout.

## 6. Optional direct API checks in Postman

Use `http://localhost:8080` consistently for all requests. Postman must retain cookies, including `JSESSIONID`; do not mix `localhost` with `127.0.0.1`, because cookies are associated with the host.

### CSRF token and login

Before each POST, PUT, or DELETE:

1. Send `GET /api/auth/csrf` in the same cookie session.
2. Copy the response's `token` value.
3. Add a request header named by `headerName` (normally `X-CSRF-TOKEN`) with that token as its value.

Fetch a new token after login, logout, or a server restart. Missing or stale tokens can produce **403**, even when the username and password are correct. GET requests do not need this header.

Register using `POST /api/auth/register`, Body → raw → JSON:

```json
{"username":"professor_a","password":"LocalReviewOnly2026!"}
```

Expected: **201**. This creates an account but does not log it in. These are example test credentials to create locally, not credentials for an existing account. Choose different values if desired; a duplicate username returns **409**.

Log in using `POST /api/auth/login`, Body → **x-www-form-urlencoded**:

```text
username: professor_a
password: LocalReviewOnly2026!
```

Expected: **200**. Do not send the login body as JSON. Incorrect credentials with a valid CSRF token return **401**. After login, `GET /api/auth/me` should return the account ID and username. An empty body on a successful login is normal.

### Event requests

For JSON bodies, use `Content-Type: application/json`. Record the ID returned by event creation; substitute it for `{id}` below. IDs are generated by the database and must not be assumed to be 1.

Create with `POST /api/events`:

```json
{
  "name":"Professor API test",
  "date":"2027-02-26",
  "time":"09:00:00",
  "location":"Study Room",
  "reminder":false
}
```

| Request | Body | Expected result |
| --- | --- | --- |
| `POST /api/events` | Creation JSON above | 201 and the created event, including its ID. |
| `GET /api/events` | None | 200 and an array of the signed-in user's events. |
| `GET /api/events/{id}` | None | 200 and the owned event. |
| `PUT /api/events/{id}/notes` | `{"notes":"First line\nSecond line"}` | 204; a subsequent GET contains the notes. |
| `PUT /api/events/{id}` | Full creation fields above with an edited name, date, time, location, or reminder | 204; general edits preserve notes. |
| `PUT /api/events/{id}/reminder` | `{"reminder":true}` or `{"reminder":false}` | 204; a subsequent GET contains the new preference. |
| `POST /api/events` | Creation JSON with `"name":""` | 400; invalid event is not created. |
| `DELETE /api/events/{id}` | None | 204; subsequent GET of that ID returns 404. |
| `POST /api/auth/logout` | None | 204; subsequent GET `/api/auth/me` returns 401. |

HTTP **204 No Content** means success with no response body. A missing event and an event owned by someone else both return **404**.

### Check ownership with a second account

Perform this check **before deleting** the first account's event:

1. While logged in as `professor_a`, create an event and record its ID.
2. Fetch a CSRF token, then POST `/api/auth/logout`.
3. Fetch a new token, register `professor_b` with a chosen password, and log in as that account using the form body described above.
4. GET `/api/auth/me` to confirm the second username. GET `/api/events` should not contain the first account's event; for a fresh second account the array is empty.
5. GET the first account's event ID: expect **404**.
6. With fresh CSRF tokens and otherwise valid bodies, attempt PUT of that event's details, notes, and reminder, then DELETE: expect **404** for each.
7. Log out and log back in as `professor_a`. GET the original event to confirm it still exists and was not changed by the second account.

These steps test server-side ownership. An empty Android screen alone would not prove that direct access to another account's event is blocked.

## 7. Troubleshooting

| Symptom | What to check |
| --- | --- |
| Backend fails to connect to the database | PostgreSQL is running, `eventhub` exists, port is 5432, the role can log in, and `EVENTHUB_DB_PASSWORD` was set in the terminal running Maven. |
| Java or build-tool version error | Backend uses Java 21. Android uses its configured Gradle/AGP versions and a compatible Gradle JDK. Check `JAVA_HOME` and Android Studio's Gradle JDK selection separately. |
| First Gradle/Maven sync fails | Allow dependency downloads; confirm the required SDK and configured dependencies are available. The archive does not contain dependency caches. |
| Port 8080 already in use | Stop the other development server or change the backend port and Android `BASE_URL` together. |
| Emulator cannot reach the API | Keep the backend running; retain `10.0.2.2` in the Android URL; use the debug build. Verify the host endpoint works in Postman. |
| HTTP 401 | Log in again. App accounts must be created in this database; old SQLite credentials do not transfer. |
| HTTP 403 in Postman | Fetch a new CSRF token in the same cookie session and send its header on the mutation request. |
| HTTP 400 | Check required JSON fields, valid date/time formats, field lengths, and that reminder is a JSON boolean. |
| HTTP 404 on an event | Verify its actual ID, current account, and whether it was deleted. |
| Flyway validation or schema error | Use the unchanged migration and a database prepared for this application. Do not manually recreate tables or alter the already-applied migration. |
| No events in the new setup | Expected: the ZIP contains source, not the development database. Create an event while logged in. |

## 8. What was verified and what remains

I manually checked authentication, validation, event creation and updates, notes, reminders, ownership restrictions, logout, and persistence in Postman. The emulator screenshots show registration checks, saved events and notes, edits that preserve notes, deletion, and reminder changes appearing in Event Details. The steps above let you repeat those checks. Any extra suggested tests are identified separately.

The ZIP was checked for integrity, and the enhanced source files were checked against their recorded hashes. Packaging did not include another build or an automated test run. The starter tests do not cover the full application.

Known limits:

- The reminder switch saves a database preference. It does not schedule or send SMS messages.
- Android has no dedicated logout action yet; backend logout is available and was tested through Postman.
- Session cookies are kept in the Android process's memory. Force-stopping the app starts a new client session on reopening; it does not invoke server logout for the previous session.
- This setup uses local HTTP for development. Production deployment and HTTPS configuration are outside the tested scope.
- A monthly calendar is still planned. Notes belong to events; separate daily notes are no longer part of the plan.
- Broader network-failure, screen-rotation, and delete-cancel tests remain follow-up work.

## 9. Source review and assistance

Useful starting points are `AuthController`, `SecurityConfig`, `EventController`, `EventRepository`, the V1 migration, and Android `ApiClient`. The event repository shows parameterized SQL and owner conditions; the Android fragments show how responses update the screens. Recently revised screens use `// CS 499 enhancement:` comments to identify changes.

I used ChatGPT/Codex for implementation suggestions, debugging, test planning, and documentation. I applied the changes and ran the manual Postman and emulator checks. The earlier project is included for comparison.
