# Privacy

What WOD Tracker collects, why, and how long we keep it. Last updated 2026-12-04.

We run WOD Tracker on servers we manage ourselves. We don't sell data, show ads, or use third-party analytics or trackers.

## Websites

This covers [wodtracker.app](https://wodtracker.app), its [workouts wiki](https://wodtracker.app/workouts/) and [roadmap.wodtracker.app](https://roadmap.wodtracker.app).

- **No accounts, cookies, analytics or ads.** The pages load nothing from other sites: fonts and scripts are served by us, and the sites' Content Security Policy blocks anything else.
- **Your unit choice stays in your browser.** The lb/kg toggle on workout pages saves your choice in your browser's local storage. It is never sent to us. Clear it by clearing the site's data in your browser.
- **Search and filters stay in the page address.** Filtering the workouts wiki runs in your browser and updates the URL (for example `?q=fran`) without contacting us. If you reload or share a filtered page, that address reaches our access logs like any other.

### Access logs

Like most websites, our servers record each request so we can keep the sites running and spot abuse:

| Recorded | Kept |
|---|---|
| IP address, date and time, the address requested, response status and size, the referring page, and your browser's user agent | Our proxy deletes its logs after 14 days. Each site's web server keeps up to 50 MB of logs and deletes the oldest first |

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
