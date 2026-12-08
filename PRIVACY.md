# Privacy

What WOD Tracker collects, why, and how long we keep it. Last updated 2026-12-08.

We run WOD Tracker on servers we manage ourselves. We don't sell data, show ads, or use third-party analytics or trackers.

## Websites

This covers [wodtracker.app](https://wodtracker.app), its [workouts wiki](https://wodtracker.app/workouts/) and [roadmap.wodtracker.app](https://roadmap.wodtracker.app).

- **No accounts, cookies, analytics or ads.** The pages load nothing from other sites: fonts and scripts are served by us, and the sites' Content Security Policy blocks anything else.
- **Your unit choice stays in your browser.** The lb/kg toggle on workout pages saves your choice in your browser's local storage. It is never sent to us. Clear it by clearing the site's data in your browser.
- **Search and filters stay in the page address.** Filtering the workouts wiki runs in your browser and updates the URL (for example `?q=fran`) without contacting us. If you reload or share a filtered page, each site's web server logs the page path only, not anything after the `?`. Our proxy keeps separate logs that this doesn't change, so it may still record the full address.

### Access logs

Like most websites, our servers record each request so we can keep the sites running and spot abuse:

| Logged by | Recorded | Kept |
|---|---|---|
| Each site's web server | IP address, date and time, request method, the page path (without the query string), response status and size, time taken, your browser's user agent, and a random request ID | Up to 100 MB of logs per site, deleting the oldest first |
| Our proxy | IP address, date and time, the address requested, response status and size, the referring page, and your browser's user agent | Deleted after 14 days |

The request ID is a random value that ties together the log lines for one request; it identifies the request, not you.

We use these logs only to troubleshoot and protect the sites. We don't combine them with other data or share them, unless the law requires it.

## Android app (not yet released)

The first version is built but not released. There is no Play Store listing, and only members install test builds. This is what it does today:

- **Your results stay on your phone.** Results are saved in a database on the device. Each result holds the workout, the date you did it, Rx or scaled, your score, optional notes (up to 500 characters), and when it was saved and last edited. Instead of a number, you can write a result out as free text, up to 500 characters, which is saved with the result. There is no name, email, account or device ID.
- **Your custom workouts stay on your phone too.** You can create your own workouts: a name, an optional description and an optional score type. They are saved in the same database as your results, with when each was created and last edited.
- **Personal records are worked out on the phone.** The app finds your best result for each workout, Rx and scaled separately, from the results already saved. It stores nothing more for this.
- **Your lb/kg choice stays on your phone.** It is saved in the app's settings and is not included in backups.
- **The app can't use the network.** It requests no Android permissions at all, not even internet access, so it can't send anything anywhere. Our build fails if any permission is added, whether by our code or by a library.
- **The workout catalog is part of the app.** The app doesn't download it.
- **No accounts, analytics, ads, trackers or crash reports.** The app uses only AndroidX, Jetpack Compose, Room and kotlinx libraries.
- **Android backup is allowed.** The app lets Android back up its database, which holds your results and custom workouts, and nothing else. If backup is on in your phone's settings, Android includes your results and custom workouts in the backup it keeps in your Google account, and copies them to a new phone when you transfer your data. That copy is between your phone and your Google account. We never receive it. You can turn backup off in your phone's settings.
- **You can delete your data.** Open a result in the app and choose Delete, or do the same for a custom workout, which deletes its results too. The score, written-out text, notes, name and description are erased. The app keeps a small record that the item was deleted, so a sync, once an app has one, can pass the delete on. For a result it holds the ID, workout, score type, date, Rx or scaled, and times. For a custom workout it holds the ID and times. Uninstalling the app, or clearing its storage in Android settings, deletes everything from the phone, those records included. A backup copy in your Google account is managed in your Google account and phone settings.

We'll update this page before the app is released, and before any of the following ship:

- **Signing in and syncing your results to our servers:** what the app sends when you sign in and sync. What the service stores is in [Accounts and sync](#accounts-and-sync-not-used-by-any-app-yet) below
- **Crash reports:** sent to an error tracker we host ourselves, so we can fix bugs. We'll list exactly what a report contains

## Accounts and sync (not used by any app yet)

The service that will hold accounts and synced results is built. No app signs in to it yet. We'll update this page before an app does, to say what that app sends. This is what the service stores and why.

- **Your account:** your email address, whether and when you verified it, and when the account was created. An account needs a verified email before it can sync.
- **Your password, if you set one:** only a hash of it, never the password.
- **Google sign-in, if you use it:** your Google account's ID and the email address in Google's sign-in token. The service checks that token with Google's public keys. It stores neither the token nor anything else from Google.
- **Sessions:** each device you sign in on gets a session. We store only a hash of its token, with when it was created and last used. It expires 180 days after its last use. Signing out deletes it. Changing your password deletes your other sessions. Resetting your password deletes them all.
- **Email codes:** to verify your email or reset your password, we email you a six-digit code. We store only a hash of it. It works for 15 minutes, and 5 wrong tries end it.
- **Email goes through Resend,** an email delivery service. Resend receives your email address and the message: the code, when it expires and what to do if you didn't ask for it. The message has no images, links or tracking pixels. Resend keeps its own records of the emails it sends.
- **Your synced results:** the same fields the Android app keeps (the workout, the date, Rx or scaled, the score and its unit, optional notes up to 500 characters, and when it was saved and last edited) plus a random ID. A result can hold free text of up to 500 characters in place of a number score. For a result of one of your custom workouts, the workout is that workout's random ID.
- **Your synced custom workouts:** the name, the optional description, the optional score type, when it was created and last edited, plus a random ID.
- **Deleted results and custom workouts:** when you delete one, its score, written-out text, notes, name and description are deleted on the server. A marker stays, so your other devices learn it was deleted. A result's marker holds its ID, workout, score type, date, Rx or scaled, and times. A custom workout's holds its ID and times. Markers are deleted with your account.
- **Server logs:** one line per request: date and time, request method, the route (the path without the query string), response status, time taken and a random request ID. No IP address, account, email, token, code, note, result, written-out text, or custom workout name or description. The service's other log lines, such as errors, hold none of these either. Requests also pass through our proxy, which logs them as the [access logs](#access-logs) table says. The service's log is kept like each site's web server log: up to 100 MB, deleting the oldest first.
- **Rate limits:** to slow down password guessing and abuse, the service counts some requests per IP address and per email address, over the last hour at most. Email addresses are counted by a hash. The counts are kept in memory only, never written to disk or logs. Old counts are cleared as the service runs, and all are gone when it restarts.
- **Error reports:** when a request fails with a server error, the service sends a report to GlitchTip, an error tracker we host ourselves. A report holds the error, where in our code it happened, the service's version and the request ID. It holds nothing about you or the request: no account, email, IP address, body, headers, cookies or query string. Database errors are cut down to a code first, because their text can quote a stored row. GlitchTip deletes reports after 90 days.
- **Backups:** every night the whole database (accounts, password hashes, sessions, codes, results and custom workouts) is backed up to a storage server we manage. Only we can read the backups. We keep the 7 newest plus the 4 newest taken on a Sunday, so a backup is deleted after about four weeks. The storage server is itself backed up to another location. The storage server keeps its own copy of that backup for 10 days; after that the copy is held only at the other location, which deletes it after 6 months.
- **Deleting your data:** deleting your account deletes your account, its sessions, its Google link, its codes and all your synced results and custom workouts at once. Copies in backups go as the backups age out, the last of them after about 6 months (see Backups). Logs and error reports hold nothing that ties them to your account. Once an app adds sign-in, it will have a way to delete your account. Until then there is no account to delete. For a request about your own data, use the contact email below.

## Changes

Every change to this page is in its [history on GitHub](https://github.com/wodtracker/.github/commits/main/PRIVACY.md).

## Contact

Questions or requests: please use [GitHub Discussions](https://github.com/wodtracker/.github/discussions) or [open an issue](https://github.com/wodtracker/.github/issues/new) in this repository, so the answer helps others too. Both are public.

For anything private, such as a request about your own data, email [peter@peterwood.dev](mailto:peter@peterwood.dev).
