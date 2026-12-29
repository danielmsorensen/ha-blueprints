# Home Assistant blueprints

[![Validate](https://github.com/danielmsorensen/ha-blueprints/actions/workflows/validate.yaml/badge.svg)](https://github.com/danielmsorensen/ha-blueprints/actions/workflows/validate.yaml)

Blueprints I use at home. Each one is validated in CI against the current
stable and beta Home Assistant releases.

| Blueprint | What it does | Import |
| --- | --- | --- |
| [Notify people at home](#notify-people-at-home) | Script: notify the phones of whoever is home, or clear a notification everywhere | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdanielmsorensen%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fscript%2Fnotify%2Fpeople_at_home.yaml) |
| [Ring until acknowledged](#ring-until-acknowledged) | Script: alarm-style notification, re-sent until someone presses a button | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdanielmsorensen%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fscript%2Fnotify%2Fring_until_acknowledged.yaml) |
| [Calendar chore task sync](#calendar-chore-task-sync) | Chore task (e.g. bins) from a calendar, on to-do lists + phones, completed everywhere at once | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdanielmsorensen%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhousehold%2Ftask_sync.yaml) |
| [Appliance finished](#appliance-finished) | Smart plug power says an appliance finished: phones of people home + Google speaker broadcast | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdanielmsorensen%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fappliance%2Fappliance_finished.yaml) |
| [Journey tracker](#journey-tracker) | Live view of a journey to you (countdown, progress, ETA), re-alerts, ringing "almost here" / "arrived" | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdanielmsorensen%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftravel%2Fjourney_tracker.yaml) |
| [Climate engine](#climate-rules) | Heats rooms from layered rule scripts + a Matrix Helper matrix, with preheat | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdanielmsorensen%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fclimate%2Fclimate_engine.yaml) |
| [Climate rule](#climate-rules) | Script: one rule for the climate engine (conditions, window, profile) | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdanielmsorensen%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fscript%2Fclimate%2Fclimate_rule.yaml) |
| [Day type](#day-type) | Today/tomorrow day type (Workday, WFH, Weekend, Holiday...) from weekdays + a calendar | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdanielmsorensen%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhousehold%2Fday_type.yaml) |
| [Set day type](#set-day-type) | Script: form to set a date range's day type (adds the calendar event) | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdanielmsorensen%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fscript%2Fhousehold%2Fset_day_type.yaml) |

---

## Notify people at home

[`blueprints/script/notify/people_at_home.yaml`](blueprints/script/notify/people_at_home.yaml)

A script that sends a notification to the given people's phones, optionally
only those at home. Phones are found from the mobile app device trackers
assigned to each person (**Settings → People**), so there's nothing to map.

### Inputs (set once on the script)

| Input | Default | Notes |
| --- | --- | --- |
| Persistent | on | Android: ongoing (Android 14+ still lets you swipe it when unlocked). iOS: time-sensitive (breaks through Focus) |
| Show on Android Auto | off | Adds `car_ui`. The HA app must be in the Android Auto launcher |
| iOS critical alert | off | Loud, ignores silent mode. Reportedly the only way onto CarPlay |
| Android channel | Household tasks | Tune sound/vibration per channel on the phone |

### Fields (passed by the caller)

`people` (required), `message`, `title`, `tag`, `action_id`, `action_title`,
`only_home` (default true), `clear` (default false: removes the tag's
notification from every listed person's phone), and:

- `data`: merged into the notification data, overriding the defaults (e.g.
  `push`, `actions`, `live_update`).
- `data_android` / `data_ios`: merged after `data`, for that platform's phones
  only.
- `platform` (default `all`): `android` or `ios` to only send to, or clear on,
  those phones.

Merges are shallow: a key you pass replaces the whole default value.

On iOS, turn on **Settings → Notifications → Announce Notifications** for the
HA app to have Siri read time-sensitive notifications in CarPlay.

## Ring until acknowledged

[`blueprints/script/notify/ring_until_acknowledged.yaml`](blueprints/script/notify/ring_until_acknowledged.yaml)

A script that sends a notification again every **Ring every** seconds, like an
alarm, until someone presses one of its buttons, or swipes it away on Android.
Each re-send plays the phone's notification sound and vibration, so the
ringer mode is respected: in vibrate mode it only vibrates.

After **Stop ringing after** seconds with no answer, it leaves one quiet
notification without buttons. Sends go through a
[Notify people at home](#notify-people-at-home) script, to everyone listed
whether home or not.

### Inputs (set once on the script)

| Input | Default | Notes |
| --- | --- | --- |
| Notify script | | A "Notify people at home" script |
| Ring every | 30 s | A little longer than the sound |
| Stop ringing after | 300 s | |

### Fields

- `people`, `tag` (required).
- `title`, `message`.
- `buttons`: a list of `{action, title}`.
- `data`, `data_android`, `data_ios`: passed to the notify script, e.g. a
  channel or sound.
- `final_message`: left behind after a timeout.
- `event_data`: copied into the done event.
- `platform`: `all` (default), `android` or `ios`.
- `keep`: don't clear the notification when answered; the caller updates it
  (e.g. a live view that rang).
- Ringing notifications can be swiped away (counts as an answer) unless
  `data` sets `persistent`/`sticky`.

### Results

Called with `response_variable`, it returns:

```yaml
result: action    # or cleared (Android swipe), cancelled, timeout
action: ACK_ID    # which button, when result is action
```

It also fires `ring_until_acknowledged_done` with `tag`, `result`, `action`
and `event_data`, so a caller can start it with `script.turn_on` and react
later. To stop it early, fire `ring_until_acknowledged_cancel` with the
`tag`.

On iOS, swiping a notification away doesn't tell Home Assistant, so iPhones
can only answer with the buttons. Give the buttons action IDs that are unique
to this alert: iOS doesn't send the tag with a button press.

## Calendar chore task sync

[`blueprints/automation/household/task_sync.yaml`](blueprints/automation/household/task_sync.yaml)

Every day at the start time it checks the calendars for events **tomorrow**.
If there are any, it:

1. Adds one task naming them all (e.g. "Garden and Recycling") to each to-do
   list, due today, such as a local HA list and Google Tasks.

   Tasks made this way don't show on a Nest display: the Google Tasks API only
   stores a date, and Nest seems to surface only tasks with a time.
2. Notifies the people at home, with a button to mark it completed.

Then until it's done:

- Anyone arriving home re-notifies everyone at home.
- Tapping the button on any phone, or ticking the task off on any list,
  completes it on every list and clears every phone.
- At the expire time on the event day, an unfinished task is removed and
  phones are cleared.

Because it reads whatever the calendar says for tomorrow, moved or one-off
collection days just work.

### Requirements

- Home Assistant 2024.10 or later.
- A script created from [Notify people at home](#notify-people-at-home).
- To-do lists that support descriptions and due dates. Local To-do and Google
  Tasks both do.

### Inputs

| Input | Example | Notes |
| --- | --- | --- |
| Calendars | The bin calendars from Waste Collection Schedule | |
| Start time (day before) | `15:00` | Create + notify |
| Expire time (event day) | `09:00` | Remove unfinished task |
| Task key | `bins` | Unique per automation |
| Task name | `{{ events }}` | `events` = tomorrow's event names joined |
| To-do lists | `todo.household_tasks`, `todo.google_tasks` | |
| People | `person.dan`, `person.ning` | |
| Notify script | `script.notify_people_at_home` | |
| Notification title / Button label | `Bin Night` / `Mark completed` | |
| Refresh lists every (minutes) | `2` | Speeds up Google Tasks sync. 0 = off |

### How it tracks the task

Each task's description holds a marker such as `[ha:bins]`, so the title can
be anything. You'll see the marker in Google Tasks. If last time's task is
still open, it's replaced rather than duplicated.

Google Tasks is normally polled every 30 minutes. While a task may be open
(start time the day before until expire time), the lists are refreshed every
few minutes so ticking it off in Google Tasks clears phones quickly.

## Appliance finished

[`blueprints/automation/appliance/appliance_finished.yaml`](blueprints/automation/appliance/appliance_finished.yaml)

Detects a finished run from a smart plug's power sensor:

1. Power above **Running above** for 1 minute: run started. Clears last
   run's notification.
2. Power below **Finished below** (8 W) for **Finished after** (45 s):
   finished. Runs shorter than **Minimum run** are ignored, which also
   absorbs long dips while a wash starts.
3. Notifies the people at home (via the notify script) with a button
   (default "Emptied"). Tapping it on any phone clears every phone.
4. Broadcasts the message on Google speakers through the Google Assistant SDK
   integration, unless in quiet hours (default 23:30–09:00) or nobody is home.
   **Broadcast rooms** are Google Home room names; empty = all speakers.

Pick thresholds from the plug's history: standby power below **Finished
below**, mid-cycle pauses shorter than **Finished after**. A restart mid-run
picks the run back up.

## Journey tracker

[`blueprints/automation/travel/journey_tracker.yaml`](blueprints/automation/travel/journey_tracker.yaml)

For two people. When one sets off towards the other, the other's phones show
a live view of the journey:

- Android Live Update / iOS Live Activity: "Dan → you", "Arrives ~18:42 ·
  23.4 km", a countdown to the ETA, a progress bar, and the ETA in the status
  bar chip. A **Stop** button on Android. Tapping opens a dashboard.
- Updates are quiet. The ETA is refreshed when the traveller's location
  changes (at most every 2 min, at least every 5 min).
- The ETA moving 3 min or more from the last alerted one alerts again (at
  most every 10 min, none after "almost here"). Android: the live view vibrates. iOS: a separate "ETA now
  18:46 (+4 min)" notification.
- **Almost here** (ETA 5 min or less, or within 2 km): rings until answered
  (every 30 s, up to 5 min), with buttons **On my way** and **Seen**.
  - Android: the live view itself rings, staying pinned at the top. Answer
    with the buttons. With a Static Maps key, a quiet notification with the
    map image comes too (Android won't pin a notification with an image).
  - iPhone: a separate notification with an interactive map (Live Activities
    can't have buttons). Answer with the buttons.
- **Arrived** (same zone, within 200 m, or ETA under 1 min): the live view
  ends. It rings again only if "almost here" wasn't answered (Android: in place
  of the live view); otherwise it's one loud notification.
- The traveller gets the answer: "Ning is coming", "Ning has seen you're
  nearly here", or after 5 min "Ning hasn't seen it" (sent with `car_ui`
  for Android Auto).
- **On my way** stays available after Seen or no answer, until pressed once:
  Android's live view gets it next to Stop; the arrival notification, and
  iPhone's "almost here" one, stay (quiet) with it until pressed or swiped.
- Gives up after 2 h. A new start for the same traveller replaces the
  running one.

### Starting

- **Automatically**: when the traveller leaves all of their trigger zones
  (e.g. work), within the time window and days. Skipped if the ETA is 9 min or
  less (already close).
- **By hand**: fire `journey_tracker_start` with the traveller, from anywhere.
  For example a script per person, for a dashboard button:

  ```yaml
  track_ning:
    alias: Track Ning
    sequence:
      - event: journey_tracker_start
        event_data:
          traveller: person.ning
  ```

If the two are already together, it ends without notifying.

### Requirements

- Home Assistant 2026.7 or later.
- The HA Companion app: Android (Live Updates need Android 16), iOS 2026.12.0
  or later on iOS 27 (Live Activities).
- A travel-time sensor for each direction, from one person to the other (e.g.
  Google Maps Travel Time with origin `person.dan`, destination
  `person.ning`). Turn its polling off: the blueprint refreshes it.
- Scripts made from [Notify people at home](#notify-people-at-home) and
  [Ring until acknowledged](#ring-until-acknowledged).

### Inputs

| Input | Example / default | Notes |
| --- | --- | --- |
| Person A / Person B | `person.dan` / `person.ning` | |
| Trigger zones (A / B) | `zone.dan_work` / `zone.ning_work` | Empty = manual only |
| Travel time A → B / B → A | `sensor.dan_to_ning` / `sensor.ning_to_dan` | |
| Notify script / Ring script | `script.notify_people_at_home` / `script.ring_until_acknowledged` | |
| After / Before / Days | `15:00` / `23:59` / Mon–Fri | Automatic starts only |
| Minimum travel time | 9 min | |
| ETA change to show / Re-alert at most every | 3 / 10 min | |
| Almost here at ETA / within | 5 min / 2 km | Straight line |
| Arrived below ETA / within | 1 min / 0.2 km | |
| Refresh at most / at least every | 2 / 5 min | |
| Give up after | 120 min | |
| Ask for a location at the start | on | |
| Key | `journey` | Tag prefix, unique per automation |
| Open when tapped | `/dashboard-home/people` | |
| Android channels | `Journeys` / `Journey alarm` | Live view / ringing |
| iOS sound | `default` | Ringing |
| Static Maps API key | | Android map image |
| Button labels, replies | `On my way`, `Seen`, `{{ receiver }} is coming`, ... | Replies are templates with `receiver` and `traveller` names |
| Debug copy to | `person.dan` | Gets the live view, plus a plain copy of alerts (no ringing, no buttons). Never the traveller |

Distances are in HA's unit system (km for metric).

### Phone setup

- **Android**: after the first ring, set the "Journey alarm" channel's sound
  (Settings → Apps → Home Assistant → Notifications). Turn off Notification
  cooldown (Settings → Notifications), or repeated rings get quieter.
- **iOS**: import a sound of 25 s or less into the app and set it as the iOS
  sound. Long-press (or set "show actions on tap") to reach the buttons.
- **Static Maps key**: a Google Cloud key restricted to the Maps Static API.

### Limits

- iOS Live Activities can't have buttons yet: Stop is Android only.
- Android 14+ lets you swipe the ringing live view away; that counts as
  Seen and the live view comes back. iOS doesn't report a swipe: use the
  buttons.
- While Android's live view rings, its countdown/progress isn't refreshed
  (the ring re-sends the same view).
- A Home Assistant restart drops a running journey; on start-up its live
  view is cleared.
- Reloading or re-importing the automation mid-journey drops it without
  clearing; press Stop or swipe away what's left.

## Climate rules

[`blueprints/automation/climate/climate_engine.yaml`](blueprints/automation/climate/climate_engine.yaml),
[`blueprints/script/climate/climate_rule.yaml`](blueprints/script/climate/climate_rule.yaml)

Heating as layered rules instead of a fixed weekly schedule.

- **Matrix** ([Matrix Helper](https://github.com/danielmsorensen/ha-matrix-helper)):
  rows are profiles (Morning, Evening, Office...), columns are **area IDs**,
  cells are temperatures. Empty cell = no opinion, `0` = off.
- **Rules**: one script per rule, made from the Climate rule blueprint and
  given the engine's label (e.g. `climate_rule`) in the save dialog. Each has
  a profile, priority, a From–To window (From = To is all day), native
  conditions, preheat and an occupancy mode. Pick the profile from the
  matrix's row entities (turn on **Row entities** in the matrix's options):
  typo-proof and survives renames. Or type the row's label instead.
  - *Required*: only while the engine's occupancy condition passes.
  - *Hold*: also with nobody home, until the unoccupied hold runs out after
    From (e.g. warm the house for 17:30 on Mondays).
  - *Always*: regardless (e.g. a heat pump setback layer).
- **Engine**: every 5 minutes and when a watched entity changes, runs every
  labelled script, then per room takes the highest-priority active rule with
  a value. Rooms nothing sets are turned off. Only changes are sent, so a
  manual thermostat tweak stays until that room's target changes. Each area's
  Better Thermostat entities are used if it has any, otherwise all its
  `climate.` entities.

Preheat: a rule with preheat starts each room early by
`(target − current) ÷ heating rate × margin`, capped by the preheat cap
helper. The rate is Better Thermostat's learned `heating_power`, or the
fallback rate until it has learned one.

**Away until** (date-and-time helper): out for the day and back at 22:00? Set
it to 22:00. While nobody is home, rules are suppressed and whatever the
rules want at 22:00 is preheated to be ready then. Someone coming home or the
time passing ends it.

If a thermostat goes unavailable (e.g. the hub drops), everything is resent
once it's back. Problems (unknown profile, a labelled script that isn't a
rule) show as a persistent notification.

**Resync:** running the engine by hand (**Run**, or `automation.trigger` from
another automation) resends every room, undoing manual thermostat changes.
E.g. a nightly automation at 23:30 so an evening tweak doesn't heat all night.

### Helpers to create

| Helper | Type | Notes |
| --- | --- | --- |
| Enabled switch | Toggle | Off = all rooms off |
| Away until | Date and time | |
| Preheat cap | Number (min) | e.g. 180; raise for a heat pump |
| State store, Active rules | Text | Max length **255** |

### Heat pump

Add a dropdown (e.g. Boiler / Heat pump) and two rows: a setback row (every
room 2–3 °C below normal, unused rooms lower) and an idle row. Then two
rules conditioned on Heat pump, occupancy *Always*: setback at the lowest
priority all day, idle above it when nobody's been home for, say, 12 hours.
In Boiler mode they don't apply, so unused rooms are off.

The rule scripts log a logbook entry each run. To hide them:

```yaml
logbook:
  exclude:
    entity_globs:
      - script.climate_rule_*
```

## Day type

[`blueprints/automation/household/day_type.yaml`](blueprints/automation/household/day_type.yaml)

Sets two dropdown helpers, today and tomorrow, whose options are the day
types (e.g. Workday, WFH, Weekend, Holiday). For each day:

1. An event in the calendar titled with an option (any case) wins; if several
   match, the shortest. Use a Local Calendar: a week-long "Holiday" event, or
   "WFH" for an odd day inside it. The [Set day type](#set-day-type) script
   adds these from a form.
2. Otherwise the weekday defaults: WFH days, weekend days, else workday.

Today is set at midnight and when a calendar event starts. Tomorrow is
refreshed hourly. A pick you make by hand in either select sticks until
midnight, and a hand-picked tomorrow becomes today at midnight. Optionally,
if one of the listed people is still home at the check time on a workday,
today becomes WFH.

## Set day type

[`blueprints/script/household/set_day_type.yaml`](blueprints/script/household/set_day_type.yaml)

A form for the Day type calendar: pick the type, the first day and
(optionally) the last day. It adds an all-day event titled with the type and
updates the today/tomorrow selects at once if the range covers them. Put it on
a dashboard as a button (tap action: more info on the script) to get the
form.

## Updating

In Home Assistant: **Settings → Automations & scenes → Blueprints**, then
**⋮ → Re-import blueprint**. Automations and scripts using it pick up the
change.

## License

MIT
