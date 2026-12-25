# Privacy

What WOD Tracker collects, why, and how long we keep it. Last updated 2026-12-25.

We run WOD Tracker on servers we manage ourselves. We don't sell data, show ads, or use third-party analytics or trackers on our sites or in the app (our email delivery service, Resend, adds an open-tracking pixel to HTML emails; see [Accounts and sync](#accounts-and-sync)).

## Table of Contents

How WOD Tracker handles your data on each website and app, and what the service behind them stores.

| Section | What it covers |
|---|---|
| [Websites](#websites) | wodtracker.app, the workouts wiki and the roadmap: what they load and keep, and the access logs |
| [my.wodtracker.app](#mywodtrackerapp) | The account site: what the browser keeps and sends, Download and Delete, Google sign-in and error reports |
| [Android app (not yet released)](#android-app-not-yet-released) | What the app stores on the phone, its permissions, backup, crash reports and deleting your data |
| [Accounts and sync](#accounts-and-sync) | What the service stores for accounts and synced results, its logs, backups, downloads and deletion |
| [Changes](#changes) | Where the history of this policy is |
| [Contact](#contact) | How to ask a question or make a request |

## Websites

This covers [wodtracker.app](https://wodtracker.app), its [workouts wiki](https://wodtracker.app/workouts/) and [roadmap.wodtracker.app](https://roadmap.wodtracker.app). The account site, [my.wodtracker.app](https://my.wodtracker.app), has [its own section](#mywodtrackerapp).

- **No accounts, cookies, analytics or ads.** The pages load nothing from other sites: fonts and scripts are served by us, and the sites' Content Security Policy blocks anything else.
- **Your unit choice stays in your browser.** The lb/kg toggle on workout pages saves your choice in your browser's local storage. It is never sent to us. Clear it by clearing the site's data in your browser.
- **Your theme choice stays in your browser.** The optional light/dark theme toggle on wodtracker.app and roadmap.wodtracker.app saves your preference (`light` or `dark`) in your browser's local storage under the key `wodtracker-theme`, and removes it when switched back to System. It sets no cookies and is never sent to us. Clear it by switching back to System or clearing the site's data in your browser.
- **Search and filters stay in the page address.** Filtering the workouts wiki runs in your browser and updates the URL (for example `?q=fran`) without contacting us. If you reload or share a filtered page, each site's web server logs the page path only, not anything after the `?`. Our proxy keeps separate logs that this doesn't change, so it may still record the full address.

### Access logs

Like most websites, our servers record each request so we can keep the sites running and spot abuse:

| Logged by | Recorded | Kept |
|---|---|---|
| Each site's web server | IP address, date and time, request method, the page path (without the query string), response status and size, time taken, your browser's user agent, the referring page, and a random request ID | Up to 100 MB of logs per site, deleting the oldest first |
| Our proxy | IP address, date and time, the address requested, response status and size, the referring page, and your browser's user agent | Deleted after 14 days |
| Our traffic summary (GoAccess) | Traffic summaries built from our web server and API logs: pages visited, status codes, referring pages, browser user agents, and visitor counts by IP address | Rolling 90 days; older days drop off automatically |

The request ID is a random value that ties together the log lines for one request; it identifies the request, not you. The web server of [my.wodtracker.app](#mywodtrackerapp) logs the same fields and keeps the same amount. GoAccess runs on our own server over those logs without browser scripts or cookies.

We use these logs and summaries only to understand traffic, troubleshoot and protect the sites. We don't combine them with other data or share them, unless the law requires it.

## my.wodtracker.app

[my.wodtracker.app](https://my.wodtracker.app) is the account site: you sign in with your WOD Tracker account and see your results, custom workouts and personal records in a browser. It only reads them. Results are logged in the Android app, and the site never sends results to us. What the service behind it stores is under [Accounts and sync](#accounts-and-sync) below.

- **No analytics, ads or cookies.** The site sets no cookies, and its requests to our service carry none. Its fonts and scripts are served by us, and its Content Security Policy blocks everything else, apart from Google's sign-in script on the home page (see [Continue with Google](#continue-with-google)). The page can connect only to our service (api.wodtracker.app) and, when error reports are on, to our error tracker.
- **Besides the framework it is built with, the site uses one library:** Sentry's browser library, for [error reports](#error-reports-from-the-site) to our own error tracker.
- **The workout catalog is part of the site.** It is built into the pages, so the site doesn't download it from us.
- **The History filter box stays in your browser.** What you type there is not sent or stored.
- **Its web server keeps the same access log** as the other sites (see [Access logs](#access-logs)).

### What your browser keeps

- **Your session.** After you create an account, sign in, use Google sign-in or reset your password, the site saves the session token our service gave it in your browser's local storage, under the key `wodtracker.session`. It saves only the token: no email address, account details, results or custom workouts.
- **Until when.** The token stays until you sign out (it is removed even if the call to end the session fails), our service answers that the session is no longer valid, or you delete your account. You can also remove it by clearing the site's data in your browser. The session on our service expires 180 days after its last use (see [Accounts and sync](#accounts-and-sync)). If your browser blocks local storage, the token is held in memory for that page only, so the next page asks you to sign in again.
- **Your theme choice.** Choosing light or dark with the theme toggle saves `light` or `dark` in your browser's local storage under the key `wodtracker-theme`, and removes it when returned to System. It is never sent to our service.
- **Everything else is in memory only.** Your account details, results and custom workouts are loaded when a page opens and are gone when it closes or you sign out. The site stores none of them, and asks the browser not to cache its calls to our service.
- **Copy details** puts the error's Ref, request ID, time, address called, status and the site's version on your clipboard. It does this only when you press it.

### What the site sends to our service

Every call goes from your browser to api.wodtracker.app, and only the calls below are made.

- **When a page opens:** an unauthenticated check for service notices such as maintenance alerts (`GET /v1/announcement`). Dismissing a notice banner stores only its ID and update timestamp in browser `sessionStorage` (cleared when the tab closes; no cookies).
- **When a page opens with a stored session** (the password reset pages excepted): a check that the session is still good, which returns your account details.
- **On the home page and a workout's page,** when signed in with a verified email: a request for all your results and custom workouts, in pages. A catalog workout's page asks for no custom workouts.
- **When you submit a form or press a button:** your email address, password or email code for creating an account, signing in, verifying your email, resetting your password and changing your password; the Google ID token for Google sign-in; and the requests for Sign out, Download my data and Delete account.
- **With each call:** the session token, when signed in, and a request ID the site makes for each thing you do (a random UUIDv7). It sends no cookies and no referring page. The service logs the request ID as [Accounts and sync](#accounts-and-sync) says. When something fails, the error screen shows the last 8 characters as `Ref XXXX-XXXX`, and Copy details is as above.
- **The address of a page** can hold a workout's name (`?slug=fran`), the random ID of one of your custom workouts (`?custom=...`) or the page to return to after signing in (`?next=...`). The site's web server doesn't log what follows the `?`, but our proxy may, as [Websites](#websites) says. Your email address and password are never in an address.
- **Nothing is logged:** the site writes nothing to your browser's console.

### Download and delete on the account page

- **Download my data.** On the account page (`/account/`), when your email is verified, you choose JSON, CSV or both, and the site asks our service for the file. The file is held in memory, handed to your browser as a download and dropped. The site keeps no copy, and what the file holds is under [Accounts and sync](#accounts-and-sync).
- **Delete account.** The account page links to `/account/delete/`, which opens without signing in. It says what is deleted: your account and everything backed up to it. Signed out, it asks you to sign in first and brings you back. Signed in, it asks you to confirm, and then our service deletes your account as [Accounts and sync](#accounts-and-sync) describes under Deleting your data. The site removes the session token from your browser. Results already on your phones stay there.

### Continue with Google

- **When it appears.** Only on the signed-out home page (`my.wodtracker.app`), not on Sign in or Create account, and only when the site is built with a Google client ID. Without one there is no button and Google's script is never requested. Only that page's Content Security Policy allows anything from Google: its sign-in hosts, and inline styles, which Google's button needs. Scripts stay limited to ours and Google's sign-in script, and every other page keeps the policy described above.
- **What Google receives.** The page requests Google's sign-in script from accounts.google.com as soon as the signed-out home page shows, before you press anything, and Google draws the button. Google receives those requests as any website would, and what its script and button do or keep is covered by [Google's privacy policy](https://policies.google.com/privacy).
- **The ID token.** When you pick a Google account, Google hands the page an ID token. The site sends it only to api.wodtracker.app, which checks it with Google, and what the service stores is under [Accounts and sync](#accounts-and-sync). The site never logs, stores or reports the token: it is held in memory only, for the call and any retry.
- **Signing out** also tells Google's script, when it is loaded, not to sign this browser in again by itself.

### Error reports from the site

- **Only when the site is built with the address of our error tracker.** Without it, the error-report library is never loaded and nothing is sent. When it is on, reports go to GlitchTip, an error tracker we host ourselves, using Sentry's browser library, and never to Sentry's servers. Opening a page sends nothing.
- **What the site reports:**
  - an uncaught error or unhandled promise failure in the page;
  - a server error (5xx) from our service, an answer the site can't read or use, a call that times out, and any other failure while you are online.

  It doesn't report being offline, an ended session, or errors you can fix yourself, such as a wrong password or code.
- **What a report holds:** the error and where in the site's code it happened, the site's version (a git commit), that it is a production build, and for a failed call its request ID, method, route and status. Every report also holds the last 5 request IDs.
- **What a report never holds:** request or response bodies, headers, cookies, query strings, tokens, passwords, email codes, email addresses, Google ID tokens, results or custom workouts. The site turns off the library's personal-data collection, tracing, session replay and trail of recent events, removes the page address, request details and user details from each report before it is sent, and cuts query strings out of error text. The library adds only its own bookkeeping, such as the time, a random event ID and its name and version.
- **IP address:** a report reaches our error tracker over the internet, so the server sees your IP address like any request. How the tracker stores it, and how long reports are kept, is as for the Android app's reports (see [Crash and error reports](#crash-and-error-reports)).

## Android app (not yet released)

The first version is built but not released. There is no Play Store listing, and only members install test builds. This is what it does today:

- **Your results are saved on your phone.** Results are saved in a database on the device. Each result holds the workout, the date you did it, Rx or scaled, your score, optional notes (up to 500 characters), and when it was saved and last edited. Instead of a number, you can write a result out as free text, up to 500 characters, which is saved with the result. A result holds the ID of the account you were signed in to when you logged it, or none if you were signed out, and no name, email or device ID. An account is optional, and what it adds is below.
- **Your custom workouts are saved on your phone too.** You can create your own workouts: a name, an optional description and an optional score type. They are saved in the same database as your results, with when each was created and last edited.
- **Personal records are worked out on the phone.** The app finds your best result for each workout, Rx and scaled separately, from the results already saved. It stores nothing more for this.
- **Your lb/kg choice stays on your phone.** It is saved in the app's settings and is not included in backups.
- **The workout catalog is part of the app.** The app doesn't download it.
- **No analytics, ads or trackers.** Besides AndroidX (including Jetpack Compose, Room, WorkManager and Credential Manager), kotlinx and OkHttp, the app uses Google's sign-in library for Sign in with Google and Sentry's Android library for crash reports. It sends crash reports only to our own error tracker, never to Sentry's servers.

### Permissions

- **Two Android permissions:** `INTERNET` and `ACCESS_NETWORK_STATE`, which lets the app tell whether a network is available. The app talks only to our own service (api.wodtracker.app) for your account and backup, and, once crash reports are switched on, to our error tracker. Picking a Google account for Sign in with Google is done by Google Play services on your phone.
- **Nothing else.** Libraries ask for more (keeping the phone awake, running in the foreground, starting at boot, fingerprint and biometric checks), and we remove those requests. The app never starts when your phone does. Our build checks the permission list and fails if anything else is added, whether by our code or by a library.

### Your account (optional)

The app works the same signed out. You can sign up and sign in with an email address and password, or with Google. What the service stores is in [Accounts and sync](#accounts-and-sync) below.

- **Your session on the phone.** The app keeps the session token and a copy of your account details: your account ID, email address, whether the email is verified, whether you have a password and whether Google is linked. They are stored encrypted, under a key that stays in the phone's Android Keystore and can't be exported, in a private file of the app. The file is not in Android backups and doesn't move to a new phone, so you sign in again there.
- **Sign in with Google.** The app uses Android's Credential Manager (part of Google Play services) to get a Google ID token for the account you pick. It sends that token only to api.wodtracker.app, which checks it with Google. The app keeps no Google token. Signing out also clears Credential Manager's state, so the next Google sign-in shows the account picker. What Google learns when you pick an account is covered by Google's own privacy policy.
- **Signing out** deletes the session on the phone at once and asks the service to end it too. If the phone is offline at that moment, the session on the service stays until it expires. Your results and custom workouts stay on the phone (see below).
- **You can delete your account** in the app. That deletes it, and everything backed up to it, on the service (see [Accounts and sync](#accounts-and-sync)).

### Backup and restore

- **Only when signed in with a verified email.** The app uploads your results and custom workouts, including the ones you deleted, to api.wodtracker.app, and downloads them on another phone where you sign in. Signed out, or with an unverified email, nothing is uploaded.
- **When it runs:** within about 10 seconds of a change, when the app starts, after you sign in, when you tap Back up now, and every 12 hours. It runs only while the phone has a network.
- **Downloading your data.** When you tap Download my data, the app first backs up anything waiting, then asks our service for the file and holds it in memory only. It writes the file only where you choose in the system file picker, and keeps no copy. What the file holds is under [Accounts and sync](#accounts-and-sync).

### Each account's results on the phone

- **Every result and custom workout belongs to one account,** the one signed in when you logged it, or to no account if you logged it signed out. Signed in, the app shows only that account's results and custom workouts. Signed out, it shows only those logged while signed out. Signing in never copies one account's results into another.
- **When you sign in,** if you have results logged while signed out, the app asks "Add to this account?" before adding them to the account. Choosing Not now leaves them as they are.
- **Signing out doesn't delete anything from the phone.** The account's results and custom workouts stay on the phone, hidden until that account signs in again. Clearing the app's data or uninstalling the app removes them.
- **Deleting your account** deletes it, and everything backed up to it, on the service. On the phone, its results and custom workouts stay and become ones logged while signed out, so anyone using the app signed out on that phone can see them. To remove them from the phone, delete them in the app, clear the app's data or uninstall the app.

### What is stored on the phone, and in Android backups

- **The database** (`wodtracker.db`) holds your results and custom workouts, for every account that has been used on the phone, and, for each account, how far the backup has got and when it last ran.
- **Android backup is allowed for the database only.** If backup is on in your phone's settings, Android includes the database in the backup it keeps in your Google account, and copies it to a new phone when you transfer your data. That copy is between your phone and your Google account. We never receive it. It includes the results of accounts that are signed out. You can turn backup off in your phone's settings.
- **One short-lived file after some updates.** After an update from a version older than v0.1.42 (to v0.1.46 or later), if you were signed in and the app finds results or custom workouts logged without an account, it saves a private file (`upgrade_offer`) that holds one thing: the ID of the account you were signed in to. The app uses it to ask once whether to add those results and custom workouts to that account, even if the database was updated in the background (for example by a backup run) before you opened the app. The file is deleted the next time the app opens, whether or not it then shows the question. It is also deleted when you choose Add or Not now, sign out or sign in.
- **A draft of the result you were logging.** If you leave the form for a new result with something typed (spaces alone don't count), including when the app goes to the background, the app keeps what you typed in a private file (`log_draft`), so the form opens filled in the next time you log that workout. The file holds at most one draft: the workout it is for, the ID of the account you were signed in to (none if you were signed out), and the form as you left it: the score, the written-out result, the notes, the date, the units and Rx or scaled. Nothing is kept while a result is being saved, or when you edit a saved result. The draft is deleted when you save a result for that workout, when you leave that workout's form with nothing typed, when you leave another workout's form with something typed (that draft replaces it), when its custom workout is deleted and when its account is deleted on the phone. Signing out or in doesn't delete it. It shows only for the account it was written under, or while signed out if it was written signed out. It is never sent to us or anywhere else, and no log or crash report holds it.
- **Besides these files, the session file and your lb/kg choice, the app writes nothing else of its own.** What it keeps only in memory, such as the last request IDs and the last failure, is gone when the app closes. Two libraries keep files in the app's private storage: WorkManager's schedule for backup runs, and, in builds that send crash reports, Sentry's installation ID and any report waiting for a network.
- **Not in Android backups:** the session file, your lb/kg choice, the `upgrade_offer` and `log_draft` files and the library files above. Only the database is included.

### Request IDs and error screens

Every call to our service carries a request ID the app makes for each thing you do. It is a UUIDv7, which is random apart from the time it was made. The service logs it with the method, route, status and time taken, as [Accounts and sync](#accounts-and-sync) says. When something fails, the error screen shows the last 8 characters as `Ref XXXX-XXXX`. If you tap Copy details, the app copies the full request ID, the time, the method and route called, the status and the app version to your clipboard. It never does this on its own.

### Crash and error reports

- **Only builds set up for it send them, and today none does.** When one does, it sends what is listed here to GlitchTip, an error tracker we host ourselves, using Sentry's Android library.
- **What the app reports:**
  - an uncaught crash;
  - the app freezing, when Android reports it as not responding. On Android 11 and later the report is sent the next time the app starts, and holds Android's record of where the app's threads were stuck (code locations only, no content);
  - an unexpected error response (4xx or 5xx) from our service, or a response the app can't read;
  - from backup: a rejected upload (HTTP 422), downloaded rows the app can't store, and, once per backup run, an ID conflict (HTTP 409).

  It doesn't report being offline, timeouts or connection drops, being signed out (401), or errors you can fix yourself (such as a wrong password, invalid code, validation error or rate limit).
- **What a report holds:** the error and where in the app it happened, the app version, whether it is a production or development build, and for a failed call its request ID, method, route and status. Every report also holds the last 5 request IDs. For a backup problem it holds the random IDs of the rows involved and the names of the fields or a reason, never what is in a row and never our service's error messages.
- **What a report never holds:** request or response bodies, the sign-in header, tokens, passwords, email codes, email addresses, query strings or cookies. The app removes query strings from addresses, including inside messages and error text, and drops bodies, headers and cookies before sending. No screenshots, no view hierarchy, no performance tracing and no session tracking.
- **What Sentry's library adds by itself,** even with its personal-data option off. We checked this against the library's source, version 8.67.0:
  - the device: manufacturer, brand, model, architecture, screen size and density, processor count and speed, memory and storage sizes and how much is free, battery level and charging, orientation, whether it is an emulator, whether it is online and the connection type, and when it booted;
  - the system: Android name, version and build, kernel version, and whether the phone looks rooted;
  - the app: its package name, version and build, which permissions it has and whether they are granted, and whether it was installed from a store (and which) or sideloaded;
  - your language and time zone;
  - a short trail of recent app events, such as screens opened, the app going to the background, network changes and low-memory warnings. Our app removes query strings from anything in it and drops bodies, headers and cookies;
  - a random installation ID, which the library saves in a private file of the app and uses as the report's user ID and device ID. It is not linked to your account, and it goes when you clear the app's data or uninstall.
- **IP address:** the app doesn't put your IP address in a report, and the library's setting that would do so is off. A report still reaches our server over the internet, so the server sees your IP address like any request. Our error tracker stores the address a report came from, shortened (the last part removed) so that it doesn't point to one connection.
- **How long:** reports are kept for 90 days, like the service's own error reports (see [Accounts and sync](#accounts-and-sync)).

### Deleting your data

- Open a result in the app and choose Delete, or do the same for a custom workout, which deletes its results too. The score, written-out text, notes, name and description are erased. The app keeps a small record that the item was deleted, so backup can pass the delete on to your other phones. For a result it holds the ID, the account, workout, score type, date, Rx or scaled, and times. For a custom workout it holds the ID, the account and times.
- Uninstalling the app, or clearing its storage in Android settings, deletes everything from the phone, those records and the session included. A backup copy in your Google account is managed in your Google account and phone settings. A backup on our service is deleted by deleting your account.

## Accounts and sync

The service that holds accounts and synced results is used by the Android app and by [my.wodtracker.app](#mywodtrackerapp). What the app sends it is under [Android app](#android-app-not-yet-released) above, and what the site sends it is under [my.wodtracker.app](#mywodtrackerapp). The page where the download link for an ended account opens is served by the service itself (see When we end an account below). This is what the service stores and why.

- **Your account:** your email address, whether and when you verified it, and when the account was created. An account needs a verified email before it can sync. Accounts may also be temporarily suspended (blocking sign-in and sync while keeping data intact) in addition to being ended or deleted.
- **Our own actions (audit log):** when one of us does something in our admin tool, the service records it.
  - **Every entry** holds the action, the time, which of us did it, the reason we wrote and a random request ID.
  - **For an action on an account** (verifying its email, suspending it or lifting that, signing it out, clearing a pending code, or ending it, including an attempt that failed) it also holds the random account ID and details such as how many sessions, results and custom workouts were affected. The service adds no email address of yours, password, code or workout content.
  - **For a change to a service announcement, the maintenance message or a service setting** it also holds the values before and after. So the text we wrote stays in the log after we edit or delete it, even if it was never shown.
  - **How long:** entries are deleted after 190 days. They stay that long even if the account is deleted sooner, so that we can account for what we did.
- **Your password, if you set one:** only a hash of it, never the password.
- **Google sign-in, if you use it:** your Google account's ID and the email address in Google's sign-in token. The service checks that token with Google's public keys. It stores neither the token nor anything else from Google.
- **Sessions:** each device or browser you sign in on gets a session. We store only a hash of its token, with when it was created and last used. It expires 180 days after its last use. Signing out deletes it. Changing your password deletes your other sessions. Resetting your password deletes them all.
- **Email codes:** to verify your email or reset your password, we email you a six-digit code. We store only a hash of it. It works for 15 minutes, and 5 wrong tries end it.
- **Email goes through Resend,** an email delivery service. Resend receives your email address and the message. We send two kinds. A code email (sent as plain text and HTML) holds the code, when it expires and what to do if you didn't ask for it, and has no links. If we end your account, we send one more, in plain text only: a notice that the account has ended, one link to download your data and when the link expires. It holds none of your data, but Resend does receive the link. Resend adds an open-tracking pixel (a tiny image) to HTML emails it sends on our behalf: if your email client loads remote images, Resend records when the email was opened along with the IP address and client details of that request, covered by [Resend's privacy policy](https://resend.com/legal/privacy-policy). We don't add images or links of our own to code emails, and Resend never receives your results or custom workouts. Resend keeps its own records of the emails it sends.
- **Your synced results:** the same fields the Android app keeps (the workout, the date, Rx or scaled, the score and its unit, optional notes up to 500 characters, and when it was saved and last edited) plus a random ID. A result can hold free text of up to 500 characters in place of a number score. For a result of one of your custom workouts, the workout is that workout's random ID.
- **Your synced custom workouts:** the name, the optional description, the optional score type, when it was created and last edited, plus a random ID.
- **Deleted results and custom workouts:** when you delete one, its score, written-out text, notes, name and description are deleted on the server. A marker stays, so your other devices learn it was deleted. A result's marker holds its ID, workout, score type, date, Rx or scaled, and times. A custom workout's holds its ID and times. Markers are deleted with your account.
- **Server logs:** one line per request: date and time, request method, the route (the path without the query string), response status, time taken and a random request ID. No IP address, account, email, token, code, note, result, written-out text, or custom workout name or description. The service's other log lines, such as errors, hold none of these either. Requests also pass through our proxy, which logs them as the [access logs](#access-logs) table says, and our traffic summary (GoAccess) reads these server logs as described there. The service's log is kept like each site's web server log: up to 100 MB, deleting the oldest first.
- **Rate limits:** to slow down password guessing and abuse, the service counts some requests per IP address and per email address, over the last hour at most. Email addresses are counted by a hash. The counts are kept in memory only, never written to disk or logs. Old counts are cleared as the service runs, and all are gone when it restarts.
- **Error reports:** when a request fails with a server error, the service sends a report to GlitchTip, an error tracker we host ourselves. A report holds the error, where in our code it happened, the service's version and the request ID. It holds nothing about you or the request: no account, email, IP address, body, headers, cookies or query string. Database errors are cut down to a code first, because their text can quote a stored row. GlitchTip deletes reports after 90 days.
- **Backups:** every night the whole database (accounts, password hashes, sessions, codes, results, custom workouts, the audit log and the deleted-account IDs below) is backed up to a storage server we manage. Only we can read the backups. We keep the 7 newest plus the 4 newest taken on a Sunday, so a backup is deleted after about four weeks. The storage server is itself backed up to another location. The storage server keeps its own copy of that backup for 10 days; after that the copy is held only at the other location, which deletes it after 6 months.
- **Downloading your data:** in the Android app (Download my data on the Account screen) or on my.wodtracker.app (Download my data on the account page), when you are signed in with a verified email, you can download your data. You choose JSON, CSV or both. CSV and both come as one zip. The file holds your account ID and email address, and every result (with its notes and written-out score) and custom workout (with its name and description). Items you deleted are left out. Our service builds the file when you ask and sends it straight to the app or your browser. We store nothing, and no email or other service carries it.
- **When we end an account:** the terms say when we can. We do it ourselves, in this order. We sign the account out everywhere. We make the same export as one zip, with the JSON and CSV files. We save it on our server in storage of its own, outside the database. Only the service can read it. We email the account's email address a link to it. Once Resend accepts the email, we delete the account and its data, as under Deleting your data. If the email can't be sent, we delete the export and keep the account.
  - **The link** opens a page on api.wodtracker.app that loads nothing from other sites. The download is a button on that page. The link works once. We delete the files right after that download, or when the link expires 7 days after the account was ended, whichever comes first. We clear expired files within about an hour.
  - **The secret part of the link** comes after the `#` in the address, which browsers never send, so it is never in our server or proxy logs. We never store it, only a hash of it, which names the files.
  - **Backups:** the export files are not in the nightly database backups, and we leave them out of our other backups too.
  - **Logs and error reports** hold no email address, link, result or custom workout.
- **Deleting your data:** deleting your account deletes your account, its sessions, its Google link, its codes and all your synced results and custom workouts at once. Copies in backups go as the backups age out, the last of them after about 6 months (see Backups). Server logs and error reports hold nothing that ties them to your account. If we ever took an action on your account, its entries in our audit log stay, with the random account ID, until they are 190 days old (see Our own actions). In the Android app, and on my.wodtracker.app, you can delete your account. You can also ask us to delete your account and data, using the contact email below. We delete the live data right away, the same way as when you delete your account in the app. Backup copies are never used to restore a deleted account. To enforce that, we keep a minimal record of each deleted account: only its random account ID and the time it was deleted, with no email address or other data. That record is kept in the database, in a folder of its own outside the database on our server, and in a list alongside our database backups. If we ever restore a backup, the restore removes every account on that list before the service starts again. Each record is deleted after 190 days (just over 6 months, once the oldest backup copy has expired).

## Changes

Every change to this policy is in its [history on GitHub](https://github.com/wodtracker/.github/commits/main/PRIVACY.md).

## Contact

Questions or requests: please use [GitHub Discussions](https://github.com/wodtracker/.github/discussions) or [open an issue](https://github.com/wodtracker/.github/issues/new) in wodtracker/.github, so the answer helps others too. Both are public.

For anything private, such as a request about your own data, email [peter@wodtracker.app](mailto:peter@wodtracker.app).
