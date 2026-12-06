# Privacy

What WOD Tracker collects, why, and how long we keep it. Last updated 2026-12-06.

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
| Each site's web server | IP address, date and time, request method, the page path (without the query string), response status and size, time taken, your browser's user agent, and a random request ID | Up to 50 MB of logs, deleting the oldest first |
| Our proxy | IP address, date and time, the address requested, response status and size, the referring page, and your browser's user agent | Deleted after 14 days |

The request ID is a random value that ties together the log lines for one request; it identifies the request, not you.

We use these logs only to troubleshoot and protect the sites. We don't combine them with other data or share them, unless the law requires it.

## Android app (not yet released)

The first version is designed to keep your workout results on your phone only, with no account and nothing sent to us. We'll update this page before the app is released, and before any of the following ship:

- **Accounts and cloud backup:** what we store, where, and how to delete it
- **Crash reports:** sent to an error tracker we host ourselves, so we can fix bugs. We'll list exactly what a report contains

## Changes

Every change to this page is in its [history on GitHub](https://github.com/wodtracker/.github/commits/main/PRIVACY.md).

## Contact

Questions or requests: please use [GitHub Discussions](https://github.com/wodtracker/.github/discussions) or [open an issue](https://github.com/wodtracker/.github/issues/new) in this repository, so the answer helps others too. Both are public.

For anything private, such as a request about your own data, email [peter@peterwood.dev](mailto:peter@peterwood.dev).
