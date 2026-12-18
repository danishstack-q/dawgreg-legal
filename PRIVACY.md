# DawgReg Privacy Policy

_Effective: December 17, 2026_

DawgReg is a browser extension that helps University of Georgia students register for classes in Athena. DawgReg is not made by, affiliated with, or endorsed by the University of Georgia.

**In short:** DawgReg keeps everything on your computer. It has no servers, no accounts, no analytics and no ads. It never sees your password, and it never sends your data to us or to anyone else.

## What DawgReg reads

DawgReg runs only on Athena's registration pages (`https://*.uga.edu/StudentRegistrationSsb/*`). While you use those pages, it reads what Athena shows you there:

- your registration terms, time ticket and Registration Status (including whether Athena reports a hold);
- your Athena plans and the classes in them;
- your current schedule (registered and waitlisted classes);
- class search results (sections, times, professors, seats);
- Athena's messages when you submit (for example "Closed Section" or "Time conflict").

DawgReg does not read your UGA password, your Duo/ArchPass codes, your grades, your financial information, or any page outside Athena registration.

## What DawgReg stores

DawgReg saves the following on your own computer, in your browser's extension storage:

- your settings: term, time ticket, ranking choices (time of day, days of week, up to 3 professors), auto-run on/off and your must-have class;
- a list of the term's sections taken from Athena's class search, so you can search courses and professors;
- your last run's results and log, so you can see what happened;
- small status flags, such as whether a run is in progress or whether Athena showed a hold.

None of this leaves your computer. Uninstalling DawgReg deletes it all.

## Who DawgReg talks to

DawgReg talks only to Athena, using your own signed-in session, and does only what you would do yourself: open your plan, click Add All and Submit, search for sections, and add or drop classes as your settings direct. DawgReg makes no other network requests. It has no server of its own and sends nothing to its developer.

## What DawgReg never does

- It never collects, sells, rents or shares your data.
- It never uses your data for advertising, credit or lending decisions, or anything else unrelated to registering you for classes.
- It never stores, sends or types your password, and never handles Duo/ArchPass.
- It never clears holds or contacts any university office for you.

DawgReg's use of information follows the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including its Limited Use requirements.

## Browser permissions and why

| Permission | Why |
|---|---|
| Access to `*.uga.edu/StudentRegistrationSsb/*` | To read and act on Athena's registration pages. No other sites. |
| `storage` | To save your settings and run results on your computer. |
| `alarms` | To wake up at your time ticket. |
| `notifications` | To tell you when a run starts, finishes or needs you. |
| `tabs`, `scripting` | To find your Athena tab and keep your Athena session from timing out before your ticket. |
| `sidePanel` | To show DawgReg beside Athena if you pin it. |

## Children

DawgReg is meant for university students and is not directed at children under 13.

## Changes

If this policy changes, the new version will be posted here with a new effective date. A change that would let any data leave your computer would be announced in the extension before it takes effect.

## Contact

Questions: open an issue at https://github.com/danishstack-q/dawgreg-legal/issues
