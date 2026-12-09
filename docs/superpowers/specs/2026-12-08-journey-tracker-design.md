# Journey tracker: design

Agreed 2026-12-04 (grilling); phone probe on Android 2026-12-08. Replaces a
one-shot "X left work, travel time Y" notification with a live, updating view
of one person's journey towards the other.

## Pieces

1. **New automation blueprint** `automation/travel/journey_tracker.yaml`. One
   instance per pair of people (A, B). Either can be the **traveller**; the
   other is the **receiver**.
2. **New script blueprint** `script/notify/ring_until_acknowledged.yaml`. Sends
   a tagged notification again and again until a button is pressed (or, on
   Android, it's swiped away), then reports which.
3. **`people_at_home` script blueprint** gets new optional fields only:
   - `data`, `data_android`, `data_ios`: objects merged into each phone's
     notification data (the platform ones only for that platform's phones).
   - `platform`: `all` (default), `android` or `ios`; sends to those phones
     only.

   Existing inputs and fields don't change.

## Starting

- **Automatic:** the traveller leaves one of their trigger zones (a list per
  person), between a start and end time on chosen weekdays. It only goes
  ahead if the ETA is more than 9 min.
- **Manual:** the event `journey_tracker_start` with `traveller:
  person.x`. Scripts in the user's config fire it ("Track Dan" / "Track
  Ning"). A manual start always goes ahead, from wherever the traveller is.
- On start:
  - Ask the traveller's phones for a fresh location (optional input).
  - If this traveller already has a journey running, it's replaced.
  - If the two are already together (arrival conditions already true), end
    quietly.

## ETA

- The pair's existing Google Travel Time sensors, one per direction
  (traveller → receiver), with polling off. Refreshed with
  `homeassistant.update_entity`.
- Refresh when the traveller's location changes, at most every 2 min, plus a
  fallback every 5 min.
- ETA = now + the sensor's duration, read in the sensor's own unit.

## Live view (receiver's phones only)

- Android Live Update / iOS Live Activity: `live_update: true` and a tag per
  traveller.
- **Title:** "{traveller} → you".
- **Message:** "Arrives ~HH:MM · {route distance}", plus " · +N min" / " ·
  −N min" once the ETA has drifted 3 min or more from the first ETA. This
  replaces the earlier "+traffic" idea: the sensor gives no number for that.
- `critical_text` = the ETA time (status-bar chip). `chronometer` + `when` =
  the ETA (counts down).
- **Progress** = elapsed ÷ (elapsed + remaining), out of 100.
- **Updates are quiet:** `alert_once`, plus `silent` on iOS.
- `sticky: true`: without it, tapping the notification cleared it (probe).
- Stop button on Android. Live Activities can't have buttons yet.
- Tapping opens a URL from an input, default `/dashboard-home/people`.

## Re-alerts

- The ETA moves 3 min or more (either way) from the last **alerted** ETA, at
  most once every 10 min:
  - Android: an update without `alert_once`, so it vibrates again.
  - iOS: a separate tagged notification, "ETA now HH:MM (+N min)", replaced
    on each change.

## Nearby and arrived

- **Nearby:** the ETA is 5 min or less, or the straight-line distance is 2 km
  or less, whichever first. Once per journey.
- **Arrived:**
  - same zone, or 200 m or less, or the ETA is under 1 min.
  - Ends the live view.
- **Nearby → ringing "{traveller} is almost here"** with a map:
  - iOS: the interactive map (`action_data`) with both pins and traffic.
  - Android: a Static Maps image. It needs a key input; if that's empty there's
    no image.
- **Arrived → ringing "{traveller} has arrived"**, but only if "almost here"
  wasn't acknowledged. Otherwise it's a normal loud notification.
- **Ringing:**
  - Channel "Journey alarm" (an input), long vibration pattern, high priority,
    `ttl: 0`.
  - iOS: time-sensitive, with a sound from an input (an imported sound of 25 s
    or less).
  - Re-sent every 30 s, up to 5 min. It follows the phone's ringer mode.
- **Buttons:**
  - **On my way** → the traveller gets "{receiver} is coming".
  - **Seen** → the traveller gets "{receiver} has seen you're nearly here" /
    "… that you've arrived".
  - Android swipe = Seen.
- **No answer within 5 min:** stop ringing, leave a quiet notification, and
  tell the traveller "{receiver} hasn't seen it".
- **Notifications to the traveller:** `car_ui` on Android, time-sensitive on
  iOS.

## Ending

- Arrived, Stop pressed, or 2 h after the start: the live view is cleared.
  Arriving also sends the arrival alert.
- An HA restart drops the running journey, so on start-up the blueprint
  clears both possible live views.

## Inputs (all with defaults except the people, sensors and scripts)

- **People and sensors:** people A/B, their trigger zones, the two ETA
  sensors.
- **Scripts:** the notify script, the ring script.
- **Key:** the tag prefix.
- **Auto-start window:** times and weekdays.
- **Thresholds:**
  - minimum ETA 9, change 3, re-alert gap 10, nearby ETA 5 (all min);
  - nearby distance 2 km;
  - arrived distance 0.2 km, arrived ETA 1 min;
  - timeout 120 min;
  - refresh 2 / 5 min.
- **Request location:** on.
- **Map and tap:** tap URL, Static Maps key.
- **Channels and sound:** live and alarm channels, iOS sound.
- **Text:** button labels, reply texts.
- **Debug people:** get a copy of everything the receiver gets.

## Phone probe results (Android, 2026-12-08)

- The Live Update chip shows `critical_text`, and `chronometer` counts down.
- An `alert_once` update is silent. Without it, the phone vibrates again.
- A Stop button on a Live Update fires `mobile_app_notification_action`
  with the tag.
- A tap clears the notification unless `sticky: true` is set.
- The styled progress keys are ignored on the stable app, so the bar is plain.
- Re-sends 30 s apart vibrate at full strength in vibrate mode.
- A swipe fires `mobile_app_notification_cleared` with the tag. A button press
  fires the action event and closes the notification.

## Not verified

- iOS:
  - whether a replacement with the same tag plays its sound again;
  - Live Activity throttling;
  - map and image together on iOS.
- Android Auto showing Live Updates.

## Rollout

- Run alongside the old automation, with Dan as the debug copy.
- Then remove the old automation's notify branch; its climate part stays.
