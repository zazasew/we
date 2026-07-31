# Police Report (Max) — rebuilt from zero

This feature was rebuilt completely after several earlier attempts kept
returning "couldn't reach the police report service" even when each attempt
had been individually "confirmed" against either a decompiled version of the
official Politiloggen app or a real device. The most likely explanation:
something specific to a given device/network path (carrier filtering, a DNS
blocker, etc.) was interfering with a single hardcoded request shape - not
that the public API is closed to outside callers (a separate, independent
open-source tool calling the same host works fine).

Rather than keep betting everything on getting one exact undocumented request
right, the new design assumes any single request can fail on any given
device/network, and is built to stay useful anyway.

## Architecture

**`PoliceDistricts.kt`** - the Settings picker (police district → municipality)
is now **fully offline**, a static, hardcoded reference of Norway's 12 police
districts and their municipalities. It has zero network dependency. This was
a deliberate fix: in every earlier version, the picker itself depended on a
live API call, so a single failed request broke the picker too, even though
this geography barely ever changes. Now the picker always works, regardless
of what the actual incident feed is doing.

**`PoliceReportFetcher.kt`** - fetches the incident feed itself:
1. Tries the `/messagethreads` request shape first (Skip/Take/SortByEnum/
   TimeSpanType/category, nested `messages` per thread).
2. If that fails for any reason, tries a second, independent `/messages`
   shape (Take/Skip, flat list) as a fallback strategy.
3. Whichever one returns real, parseable data wins. Both failing outright
   just means "try again later" - it doesn't have to mean "no report."
4. **The last successful fetch is cached to disk** (`police_report_cache.json`
   in the app's private files dir). If a refresh fails, the cached report is
   served instead, so a temporary network hiccup never means the report
   disappears - only a genuinely first-ever failure with no prior successful
   fetch surfaces a hard error.
5. That hard-error message is diagnostic-rich on purpose: which strategies
   were tried and what each one actually returned (HTTP status, byte count),
   so a real failure is readable from the error text alone.
6. Every incident's text is translated to English once (cached after that),
   and its real timestamp is preserved so the UI can show an actual date and
   time, not a vague "a few hours ago."
7. Tapping an incident opens its Politiloggen source page (`politiet.no/en/...`
   the English-language version of the site).

## Settings

Exactly two fields, matching the official app's own picker:
1. **Police district** dropdown (Agder, Finnmark, Innlandet, Møre og Romsdal,
   Nordland, Oslo, Sør-Vest, Sør-Øst, Troms, Trøndelag, Vest, Øst).
2. **Municipality/city** dropdown, scoped to whichever district is selected.

No freeform "type a municipality directly" option - removed on request, since
the two-step picker already covers every real municipality.

## Dashboard

A spinning shield icon (🛡️, matching Max's own mascot animation style) appears
next to the weather-alert icon whenever there's a fresh, unseen police report.
Tapping it opens Max's full report and marks the current incidents as seen.

## Background refresh

A WorkManager job checks for new incidents every hour when police alerts are
enabled, independent of whether the app is open, and posts a notification if
anything new shows up.

## If it still fails

Because every failure mode now surfaces its actual cause in the error text
(rather than one generic message), the most useful thing to do if this ever
errors again is to report that exact message back - it will say precisely
which request strategies were attempted and what happened with each one,
which is enough to diagnose without another guessing round.
