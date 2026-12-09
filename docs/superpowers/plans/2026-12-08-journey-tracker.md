# Journey tracker implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the one-shot "X left work" notification with a live, updating
view of one person's journey towards the other. It re-alerts on ETA changes,
rings when the traveller is nearby or has arrived, and sends the traveller
"coming" / "seen" replies.

**Architecture:**
- Two new blueprints:
  - `ring_until_acknowledged`: a generic script that loops a tagged
    notification until a button is pressed.
  - `journey_tracker`: one automation run per journey. A loop waits for
    location changes, refreshes the ETA and updates the live view.
- `people_at_home` gets optional per-platform data and a platform filter, so
  one notify path serves Android and iOS payloads.

**Tech stack:** Home Assistant blueprint YAML and Jinja templates. CI runs
`yamllint --strict` plus HA `check_config`, which only validates the schema.
Behaviour is checked on the real Pixel and in Developer tools.

**Spec:** `docs/superpowers/specs/2026-12-08-journey-tracker-design.md`

## Global constraints

- Follow `CLAUDE.md` conventions:
  - path `blueprints/<domain>/<category>/<name>.yaml`;
  - `author: Daniel Sørensen`;
  - `source_url` = the `blob/main` URL;
  - current syntax (`triggers:`/`actions:`/`conditions:`);
  - inputs used in trigger templates go in `trigger_variables`;
  - no personal entity IDs in blueprints.
- **Never change or remove existing `people_at_home` inputs or fields.** New
  fields are optional and default to the current behaviour.
- `homeassistant.min_version`:
  - `ring_until_acknowledged` → `2025.4.0`. Loop state relies on a
    `variables` step updating outer-scope variables. Verify this in Task 2
    Step 2.
  - `journey_tracker` → `2026.7.0`, the floor for Live Activity / Live Update
    support in Core.
- Every new blueprint gets two CI instances in `test/config`: one setting
  every input, one with only the required inputs.
- Copy rules:
  - no gendered pronouns;
  - reply texts use `{{ receiver }}` / `{{ traveller }}` (the person's
    friendly name).
- **Event names (public contract):**
  - `journey_tracker_start` `{traveller}`
  - `journey_tracker_stop` `{key, traveller, journey_id}`
  - `ring_until_acknowledged_cancel` `{tag}`
  - `ring_until_acknowledged_done` `{tag, result, action, event_data}`
- **Tags**, with `<slug>` = the traveller's entity ID without `person.`:
  - live view: `<key>_<slug>`
  - ringing alert: `<key>_<slug>_alert`
  - iOS ETA-change notification: `<key>_<slug>_eta`
  - reply to traveller: `<key>_<slug>_reply`
  - Stop button action: `<key>_<slug>_STOP`
  - ringing button actions: `<alert tag>_OMW` and `<alert tag>_SEEN`
- Nothing is sent to Ning's iPhone during testing. Live checks use the
  fixtures below, never `person.ning`.
- `check_config` only runs in CI (there's no Docker locally). Run `yamllint
  --strict .` locally before every push.

## Review focus

1. **HA restart mid-journey.** The run is lost and the live view would sit
   frozen on the phone. Expected: on `homeassistant_started`, both pair tags'
   live views and alerts are cleared (Task 3, Step 6 check).
2. **ETA sensor `unknown`/`unavailable`** (API error or quota). Expected:
   - automatic start: abandoned silently;
   - manual start: the live view says "ETA updating…";
   - a refresh that fails keeps the last ETA, with no re-alert, nearby or
     arrival based on a missing value (Task 3 render check B).
3. **ETA sensor in a different unit** (the user changed its display unit to
   min). Expected: converted from `unit_of_measurement` (h/min/s), not
   assumed to be hours (Task 3 render check A).
4. **Already together at start** (a manual start while in the same car).
   Expected: the arrival conditions are already true, so it ends quietly with
   no live view and no ringing (Task 4, Step 5 check).
5. **Traveller or receiver has no coordinates** (`distance()` returns none).
   Expected: treated as far away. Never nearby or arrived on distance; the
   ETA rules still apply (Task 4 render check).

## Live test fixtures (Dan's HA, temporary, created by Dan before Task 3)

| Fixture | Setup |
|---|---|
| `person.journey_test` | A person with **no** device trackers. It has no phone, so notifications to it go nowhere; no coordinates, so `distance()` is none (review focus 5). |
| `input_number.journey_test_eta` | 0–60, step 0.5, min. The slider sets the ETA. |
| `sensor.journey_test_eta` | Template sensor, `state: "{{ states('input_number.journey_test_eta') }}"`, `unit_of_measurement: min`, `device_class: duration`. Exercises the unit conversion (review focus 3). |
| Test journey instance | A = `person.dan`, B = `person.journey_test`, both ETA sensors = `sensor.journey_test_eta`, zones empty, `request_location: false`, `debug_people: [person.dan]`. |

Start a test journey with event `journey_tracker_start` `{traveller:
person.journey_test}`. Dan receives the live view and alerts. Replies go to
`person.journey_test` (nowhere) and to Dan as the debug copy.

Delete the fixtures after Task 5.

---

### Task 1: `people_at_home`: per-platform data and platform filter

**Files:**
- Modify: `blueprints/script/notify/people_at_home.yaml` (fields, `targets`
  and `notification_data` variables, the repeat loop)
- Modify: `README.md` (the "Fields" paragraph of "Notify people at home")

**Interfaces:**
- Produces new optional script fields, used by Tasks 2–5:
  - `data` (object, default `{}`)
  - `data_android` (object, default `{}`)
  - `data_ios` (object, default `{}`)
  - `platform` (select `all|android|ios`, default `all`)
- Per phone, the data sent = current `notification_data`, then `data`, then
  `data_<platform>`. The merge is shallow and later keys win: a caller's
  `push` replaces the whole `push` dict, and `actions` replaces the
  `action_id` button.
- Platform = `ios` when `device_attr(device, 'manufacturer') == 'Apple'`,
  else `android`. `platform` filters both sending and `clear`.

- [ ] **Step 1: Render check (fails first).** In HA Developer tools →
  Template, render the new `targets` template with `people_list =
  ['person.dan', 'person.ning']`. Expected:
  - `[{"service": "notify.mobile_app_pixel_11_pro", "platform": "android"},
    {"service": "notify.mobile_app_nings_iphone", "platform": "ios"}]`
  - With `platform = 'android'`, only the Pixel entry.

  (The current template returns bare strings, so this check fails until
  Step 2.)
- [ ] **Step 2: Implement.**
  - `targets` becomes a list of `{service, platform}`.
  - The loop builds each phone's data as `notification_data` merged with
    `data` and then `data_android` or `data_ios`, using `dict(d, **extra)`.
  - `clear` keeps sending `message: clear_notification` with the tag,
    filtered by `platform`.
  - Add the four fields with `object:` / `select:` selectors.
- [ ] **Step 3: Re-render the Step 1 template.** Expected: PASS.
- [ ] **Step 4: Lint.** Run `yamllint --strict .`. Expected: no output.
- [ ] **Step 5: README.** Add the four fields to the fields list, one line
  each, with the merge order.
- [ ] **Step 6: Commit, push, open a draft PR.** CI only runs on
  `pull_request`.

  ```bash
  git add blueprints/script/notify/people_at_home.yaml README.md docs/
  git commit -m "feat(people_at_home): optional per-platform data and platform filter"
  git push -u origin feat/journey-tracker
  gh pr create --draft --title "Journey tracker: live travel notifications" --body "WIP, see docs/superpowers/plans/2026-12-08-journey-tracker.md"
  ```

  Expected: CI `yamllint` and `check_config (stable)` are green.
- [ ] **Step 7: Live check on the Pixel (Dan re-imports `people_at_home`
  from the branch URL).**
  - Developer tools → Actions → `script.notify_people_at_home` with:
    - `people: [person.dan]`, `only_home: false`, `title: T`, `message: M`;
    - `platform: android`;
    - `data_android: {live_update: true, sticky: true, critical_text: "12:00"}`.

    Expected: a Live Update with the chip "12:00".
  - Run the same with `platform: ios`. Expected: nothing arrives.
  - The existing appliance and bin automations still notify. That's the
    regression check: data defaults to `{}`.

---

### Task 2: `ring_until_acknowledged` script blueprint

**Files:**
- Create: `blueprints/script/notify/ring_until_acknowledged.yaml`
- Modify: `test/config/scripts.yaml` (two instances)
- Modify: `README.md` (table row with import badge, plus a section)

**Interfaces:**
- **Consumes:** the Task 1 fields on the notify script.
- **Script inputs:**
  - `notify_script` (script entity)
  - `interval` (s, default 30, 10–300)
  - `max_duration` (s, default 300, 30–3600)
- **Fields:**
  - `people` (required)
  - `tag` (required)
  - `title`
  - `message`
  - `buttons`: list of `{action, title}`
  - `data`, `data_android`, `data_ios`
  - `final_message` (default = `message`)
  - `event_data` (object, echoed back)
- **Behaviour:**
  - Every `interval`, send through `notify_script` with:
    - `only_home: false`;
    - the caller's data plus `{actions: buttons, persistent: false}`, so a
      swipe is possible.
  - Stop on:
    - a `mobile_app_notification_action` whose `action` is in the button
      actions;
    - a `mobile_app_notification_cleared` with `tag == tag`;
    - a `ring_until_acknowledged_cancel` with `tag == tag`;
    - `max_duration`.
- **On finishing:**
  - an action or a swipe: `clear` the tag on all `people`;
  - a timeout: send `final_message` once more on the same tag, with data
    plus `{actions: [], alert_once: true, push: {interruption-level:
    passive}}`;
  - a cancel: send nothing.
- **Output:**
  - Returns the response `{result: action|cleared|cancelled|timeout,
    action: <id or "">}` via `stop: … response_variable`.
  - Fires `ring_until_acknowledged_done` `{tag, result, action,
    event_data}`.
- `mode: parallel`, `max: 20`.

Wait loop. `wait_for_trigger` can't match a dynamic list, so it wakes on any
event of the three types and ignores the ones that aren't for this tag:

```
next_send = now; deadline = now + max_duration
repeat until result is set or now >= deadline:
  if now >= next_send: send; next_send = now + interval
  wait_for_trigger [action event, cleared event, cancel event]
      timeout = min(next_send, deadline) - now
  if wait.trigger matches this tag/buttons: set result (and action)
result = result or 'timeout'
```

- [ ] **Step 1: Add the CI instances (fails first).** In
  `test/config/scripts.yaml`:

  ```yaml
  ring_until_acknowledged:
    alias: "CI ring_until_acknowledged: all inputs"
    use_blueprint:
      path: notify/ring_until_acknowledged.yaml
      input:
        notify_script: script.notify_people_at_home
        interval: 30
        max_duration: 300

  ring_until_acknowledged_defaults:
    alias: "CI ring_until_acknowledged: defaults only"
    use_blueprint:
      path: notify/ring_until_acknowledged.yaml
      input:
        notify_script: script.notify_people_at_home
  ```

  Push. Expected: CI `check_config` FAILS because the blueprint is not
  found.
- [ ] **Step 2: Check variable scoping.** Create and run a throwaway script:

  ```yaml
  sequence:
    - variables: {n: 0}
    - repeat:
        count: 3
        sequence:
          - variables: {n: "{{ n + 1 }}"}
    - variables: {r: {n: "{{ n }}"}}
    - stop: done
      response_variable: r
  ```

  Expected: the response is `{n: 3}`. If it's `{n: 0}`, stop and report:
  the loop designs in Tasks 2–5 depend on this behaviour.
- [ ] **Step 3: Implement the blueprint** to the interface above, with
  `min_version: 2025.4.0`.
- [ ] **Step 4: Check.** Run `yamllint --strict .`, then push. Expected: CI
  green.
- [ ] **Step 5: Live check on the Pixel.** Dan imports from the branch URL
  and creates the script.
  - **Run 1**, `max_duration: 60`, buttons `[{action: P_OMW, title: On my
    way}, {action: P_SEEN, title: Seen}]`: press Seen on the second ring.
    Expected: the response is `{result: action, action: P_SEEN}`, the
    notification is cleared, and the done event appears in Dev tools →
    Events.
  - **Run 2:** swipe it away. Expected: `{result: cleared}`.
  - **Run 3:** don't touch it. Expected: about 2–3 rings, then one quiet
    notification without buttons, then `{result: timeout}`.
- [ ] **Step 6: README.** Add the table row, with the badge URL-encoded from
  the `blob/main` URL, plus a section: inputs, fields, results, events, and
  a note that iOS can only acknowledge by button.
- [ ] **Step 7: Commit.**

  ```bash
  git add blueprints/script/notify/ring_until_acknowledged.yaml test/config/scripts.yaml README.md
  git commit -m "feat: ring_until_acknowledged script blueprint"
  ```

---

### Task 3: `journey_tracker` core: start, ETA refresh, live view, Stop, timeout

**Files:**
- Create: `blueprints/automation/travel/journey_tracker.yaml`
- Modify: `test/config/automations.yaml` (two instances)

**Interfaces:**
- **Consumes:** the Task 1 fields, the Task 2 cancel event, and the tag and
  event names from Global constraints.
- **Produces, for Tasks 4–5:**
  - Loop variables:
    - `traveller`, `receiver`, `recipients` (receiver plus debug people,
      unique)
    - `traveller_name` / `receiver_name` (friendly names)
    - `tag`, `journey_id` (`context.id`)
    - `start_ts`, `eta_min` (float or none), `eta_ts`, `first_eta_ts`
    - `last_refresh_ts`
  - One choose branch per trigger ID: `start_a`, `start_b`, `manual`,
    `ha_start`.

**Inputs** (name, then default):

| Input | Default |
|---|---|
| `person_a`, `person_b` | (required) |
| `a_zones`, `b_zones` (zone, multiple) | `[]` |
| `eta_a_to_b`, `eta_b_to_a` (sensor) | (required) |
| `notify_script`, `ring_script` | (required) |
| `key` | `journey` |
| `after` / `before` (time) | `15:00:00` / `23:59:00` |
| `weekdays` | mon–fri |
| `min_eta` | 9 |
| `refresh_min` / `refresh_max` (min) | 2 / 5 |
| `timeout` (min) | 120 |
| `request_location` | true |
| `tap_url` | `/dashboard-home/people` |
| `live_channel` | `Journeys` |
| `stop_label` | `Stop` |
| `debug_people` | `[]` |

Task 4–5 inputs are added in those tasks.

**Triggers** (`trigger_variables`: the people and zones):

```yaml
- trigger: template            # id start_a; start_b mirrors it
  value_template: >-
    {{ a_zones | count > 0 and
       (state_attr(person_a, 'in_zones') or []) | select('in', a_zones) | list | count == 0 }}
  id: start_a
- trigger: event
  event_type: journey_tracker_start
  id: manual
- trigger: homeassistant_started
  id: ha_start
```

`mode: parallel`, `max: 10`.

**Converting the ETA** (used wherever the sensor is read):

```jinja
{% set s = states(eta_sensor) %}
{% set f = {'h': 60, 'min': 1, 's': 1/60, 'd': 1440}.get(state_attr(eta_sensor, 'unit_of_measurement'), 60) %}
{{ (s | float * f) if is_number(s) else none }}
```

**Journey run:**
1. The automatic branches need the time and weekday condition. The manual
   branch needs `traveller in [person_a, person_b]`.
2. Fire `journey_tracker_stop` (this key, this traveller, this
   `journey_id`). Fire `ring_until_acknowledged_cancel` for the alert tag.
3. If `request_location`, send through the notify script to `[traveller]`
   with `only_home: false`:
   - `platform: ios`, `message: request_location_update`;
   - `platform: android`, `message: command_update_sensors`.

   Then `wait_for_trigger` a state change of the traveller, with a 10 s
   timeout, continuing on timeout.
4. **Loop.** The first iteration skips the wait. Afterwards:
   - `wait_for_trigger`, timeout `refresh_max`:
     - a state change of the traveller, which includes attribute-only GPS
       changes;
     - `journey_tracker_stop`;
     - `mobile_app_notification_action`;
     - `ring_until_acknowledged_done`.
   - Events not for this journey are ignored.
   - `journey_tracker_stop` with another `journey_id`: exit without
     clearing.
   - The Stop action (`<tag>_STOP`), or `now − start_ts > timeout`: clear the
     live view through the notify script with `clear: true`, then exit.
   - Skip the refresh when `now − last_refresh_ts < refresh_min` and the
     wake was a location change.
5. **Refresh:**
   - `homeassistant.update_entity` on the direction's sensor, then the ETA
     conversion.
   - If the result is none, keep the previous `eta_min`/`eta_ts`.
   - On the first iteration only:
     - an automatic start with `eta_min` none or ≤ `min_eta`: exit;
     - set `first_eta_ts`.
6. **Live view** through the notify script:
   - `people: recipients`, `only_home: false`, `tag: tag`;
   - `title: "{{ traveller_name }} → you"`;
   - `message`: "Arrives ~HH:MM · {distance attr}" plus " · ±N min" when
     `|eta_ts − first_eta_ts| ≥ 3 min`, or "ETA updating…" when the ETA is
     none.
   - `data`:
     - `live_update`, `sticky`, `chronometer`, `when: eta_ts`,
       `critical_text: HH:MM`;
     - `progress`: elapsed ÷ (elapsed + remaining) × 100, rounded;
       `progress_max: 100`;
     - `notification_icon: mdi:car`, `channel: live_channel`;
     - `url`/`clickAction: tap_url`;
     - `actions: [{action: <tag>_STOP, title: stop_label}]`.
   - Every send after the first adds `alert_once: true` and `silent: true`.
   - The `ha_start` branch clears both pair tags and both alert tags through
     the notify script (`people: [a, b] + debug`, `clear: true`).

- [ ] **Step 1: Add the CI instances (fails first).** In
  `test/config/automations.yaml`: `ci_journey_tracker_all` sets every input,
  including Task 4–5 inputs once they exist, using `person.one` /
  `person.two`, `zone.work_one`, `sensor.one_to_two`, `sensor.two_to_one`,
  `script.notify_people_at_home`, `script.ring_until_acknowledged`.
  `ci_journey_tracker_minimal` sets only the required inputs. Push. Expected:
  CI FAILS, blueprint not found.
- [ ] **Step 2: Implement** the blueprint as above, with `min_version:
  2026.7.0`.
- [ ] **Step 3: Lint, push, CI.** Expected: green.
- [ ] **Step 4: Render check A (unit).** In Dev tools → Template, render the
  ETA conversion against `sensor.ning_to_dan`, then against a stand-in with
  `unit_of_measurement: min` (use `states()` and `state_attr()` replaced by
  literals). Expected:
  - hours: `state × 60`;
  - min: the state unchanged.
- [ ] **Step 5: Render check B (unavailable).** Render with the literal state
  `unavailable`. Expected: `None`, and the message template gives
  "ETA updating…".
- [ ] **Step 6: Live check on the Pixel**, using the test journey instance
  from the fixtures.
  1. Set the slider to 20 and start. Expected: a Live Update "Journey test →
     you" with the chip at about now+20 min and a countdown.
  2. Set the slider to 18 and wait 5 min. Expected: one quiet update with the
     chip at about +18.
  3. Press Stop. Expected: the notification is cleared and the run ends.
  4. Start again, then restart HA. Expected: the live view is cleared after
     start-up (review focus 1).
  5. Set the slider to `unknown` with Dev tools → States, then start.
     Expected: "ETA updating…" (review focus 2).
- [ ] **Step 7: Commit.**

  ```bash
  git add blueprints/automation/travel/journey_tracker.yaml test/config/automations.yaml
  git commit -m "feat(journey_tracker): live journey view with ETA refresh"
  ```

---

### Task 4: Re-alerts, nearby and arrival detection

**Files:**
- Modify: `blueprints/automation/travel/journey_tracker.yaml`
- Modify: `test/config/automations.yaml` (`ci_journey_tracker_all` gets the
  new inputs)

**Interfaces:**
- **Consumes:** the Task 3 loop variables.
- **Produces, for Task 5:** loop variables `nearby_done` (bool),
  `almost_acked` (bool), and the two decision points "nearby fired" and
  "arrived". Task 5 swaps the notifications at those points.

**New inputs** (name, then default):

| Input | Default |
|---|---|
| `eta_change` (min) | 3 |
| `realert_gap` (min) | 10 |
| `nearby_eta` (min) | 5 |
| `nearby_km` | 2 |
| `arrived_km` | 0.2 |
| `arrived_eta` (min) | 1 |
| `static_maps_key` | `""` |
| `alarm_channel` | `Journey alarm` |
| `ios_sound` | `default` |

**Rules, evaluated after each refresh:**
- `dist` = `distance(traveller, receiver)`. Treat none as `9999`.
- **Arrived:**
  - `states(traveller) == states(receiver)` and that state isn't
    `not_home`/`unknown`/`unavailable`;
  - or `dist ≤ arrived_km`;
  - or (`eta_min` not none and `eta_min < arrived_eta`).

  Then clear the live view, send the arrival notification and exit. On the
  first iteration, exit without any notification (review focus 4).
- **Nearby, if not yet `nearby_done`:** `dist ≤ nearby_km`, or (`eta_min`
  not none and `eta_min ≤ nearby_eta`).
  - Send a nearby notification on the alert tag:
    - title "{{ traveller_name }} is almost here", message "~HH:MM";
    - `data`: `channel: alarm_channel`, `importance: high`,
      `vibrationPattern: "0,800,400,800,400,800,400,800"`, `group: journey`,
      `persistent: false`,
      `push: {interruption-level: time-sensitive, sound: ios_sound}`.
      These values were probed on the Pixel; `group` avoids Android 16
      auto-grouping silencing re-sends.
  - Set `nearby_done`.
- **Map:**
  - `data_ios.action_data` = `{latitude, longitude}` of the receiver,
    `{second_latitude, second_longitude}` of the traveller (all strings),
    `shows_line_between_points: true`, `shows_traffic: true`. Omit a key to
    mean false: these keys are presence checks.
  - `data_android.image`, only when `static_maps_key` is set:

    ```
    https://maps.googleapis.com/maps/api/staticmap?size=640x320&scale=2&markers=color:green%7C{t_lat},{t_lon}&markers=color:red%7C{r_lat},{r_lon}&key={static_maps_key}
    ```
- **Re-alert:** when `eta_ts` is set and `|eta_ts − alerted_eta_ts| ≥
  eta_change × 60` and `now − last_alert_ts ≥ realert_gap × 60`:
  - Instead of that iteration's normal quiet update, send the live view
    without `alert_once`/`silent`, with `platform: android`.
  - Send the quiet live view (`platform: ios`) plus a separate notification
    with `platform: ios`, tag `<tag>_eta`, "ETA now HH:MM (±N min)".
  - Set `alerted_eta_ts` and `last_alert_ts`.
  - `alerted_eta_ts` starts as `first_eta_ts`.
- **On exit** (any reason): clear `<tag>_eta`.

- [ ] **Step 1: Render check (fails first).** In Dev tools, render the
  arrived/nearby expressions with literals:
  - `dist=None, eta_min=None` → `arrived=False, nearby=False`
  - `dist=0.15` → `arrived=True`
  - `dist=1.5, eta_min=8` → `nearby=True`
  - `eta_min=0.5` → `arrived=True`

  The expressions don't exist yet, so this fails.
- [ ] **Step 2: Implement** the rules above in the loop and add the inputs
  to the CI instance.
- [ ] **Step 3: Re-render Step 1.** Expected: all four as listed. This
  covers review focus 5.
- [ ] **Step 4: Lint, push.** Expected: CI green.
- [ ] **Step 5: Live check**, using the test journey instance with
  `realert_gap: 0`. Add a Static Maps key once Dan has one. The test person
  has no coordinates, so the map image is skipped and only the ETA rules
  fire (review focus 5).
  1. Slider at 20, start. After the first update, set it to 14 and wait for
     the next refresh. Expected: that update vibrates (an Android re-alert).
  2. Set the slider to 4. Expected: "Journey test is almost here" on the
     alarm channel, and the Live Update continues.
  3. Set the slider to 0.5. Expected: the Live Update is cleared and the
     arrival notification appears.
  4. Slider at 0.5, then start. Expected: it ends at once with no
     notification (review focus 4).
- [ ] **Step 6: Commit.**

  ```bash
  git commit -am "feat(journey_tracker): re-alerts, nearby map and arrival"
  ```

---

### Task 5: Ringing alerts, buttons, replies to the traveller

**Files:**
- Modify: `blueprints/automation/travel/journey_tracker.yaml`
- Modify: `test/config/automations.yaml`

**Interfaces:**
- **Consumes:** Task 2 (`ring_script` via `script.turn_on` with
  `variables`), and the Task 4 decision points.
- **Produces:** the `ring_done` trigger branch.

**New inputs** (name, then default):

| Input | Default |
|---|---|
| `omw_label` / `seen_label` | `On my way` / `Seen` |
| `reply_omw` | `{{ receiver }} is coming` |
| `reply_seen_almost` | `{{ receiver }} has seen you're nearly here` |
| `reply_seen_arrived` | `{{ receiver }} has seen that you've arrived` |
| `reply_not_seen` | `{{ receiver }} hasn't seen it` |

**Changes:**
- **Nearby** calls `ring_script` instead of the plain notification. Same
  title, message and data as Task 4, and:
  - `buttons`: `[{action: <alert tag>_OMW, title: omw_label}, {action:
    <alert tag>_SEEN, title: seen_label}]`;
  - `event_data`: `{key, traveller, receiver, stage: almost}`.
- **Arrived:**
  - If `almost_acked`: a plain loud notification "{{ traveller_name }} has
    arrived" on the alert tag (alarm channel, time-sensitive).
  - Otherwise: fire `ring_until_acknowledged_cancel` for the alert tag, then
    `ring_script` with `stage: arrived` and the same buttons.
- **Loop:** a `ring_until_acknowledged_done` for this alert tag with result
  `action` or `cleared` sets `almost_acked: true`.
- **New trigger** `ring_until_acknowledged_done` (id `ring_done`).
  - Condition: `trigger.event.data.event_data.key == key`.
  - Branch:
    - `receiver`/`traveller` names come from `event_data`; the reply texts are
      defined as variables after them, so their templates render;
    - result `cancelled`: nothing;
    - action ending in `_OMW`: `reply_omw`;
    - `_SEEN` or `cleared`: `reply_seen_<stage>`;
    - `timeout`: `reply_not_seen`.
  - Send the reply through the notify script:
    - `people: [traveller] + debug`, `only_home: false`;
    - tag `<key>_<slug>_reply`, title = the reply text;
    - `data`: `car_ui: true`, `persistent: false`,
      `push: {interruption-level: time-sensitive}`.

- [ ] **Step 1: Update the CI instance** with all new inputs, push. Expected:
  CI FAILS (unknown input names in the instance) until Step 2.
- [ ] **Step 2: Implement** the changes above.
- [ ] **Step 3: Lint, push.** Expected: CI green.
- [ ] **Step 4: Live check on the Pixel**, using the test journey instance.
  Replies reach Dan through `debug_people`. Start at 20 each time, then set
  the slider to 4 to make it ring.
  1. Press On my way. Expected: the ringing stops, and the reply "Dan is
     coming" arrives (via `car_ui`).
  2. Start again and swipe. Expected: the reply "Dan has seen you're nearly
     here".
  3. Start again and leave it 5 min. Expected: a quiet notification is left
     behind, and the reply "Dan hasn't seen it".
  4. Start again, press Seen, then set the slider to 0.5. Expected: a plain
     loud "Journey test has arrived" with no ringing.
  5. Start again, ignore "almost here", and set the slider to 0.5 within
     1 min. Expected: the arrival rings, replacing "almost here".
  6. Delete the fixtures.
- [ ] **Step 5: Commit.**

  ```bash
  git commit -am "feat(journey_tracker): ringing alerts with replies to the traveller"
  ```

---

### Task 6: Docs, example scripts, PR ready

**Files:**
- Modify: `README.md` (table row with import badge, the "Journey tracker"
  section, example manual-start scripts)
- Modify: the PR description

- [ ] **Step 1: README section:**
  - what it does;
  - requirements:
    - HA 2026.7+;
    - iOS app 2026.12.0+ on iOS 27;
    - Google Travel Time sensors with polling off;
    - the two scripts;
  - an inputs table, with `person.dan` / `person.ning` as examples only;
  - a phone setup checklist:
    - the Android "Journey alarm" channel sound, plus Notification cooldown
      off;
    - an iOS sound import of 25 s or less, plus "show actions on tap";
    - a Static Maps key restricted to that API;
  - the manual-start script example:

    ```yaml
    track_ning:
      alias: Track Ning
      sequence:
        - event: journey_tracker_start
          event_data:
            traveller: person.ning
    ```

  - known limits: no buttons on iOS Live Activities, iOS acknowledges by
    button only.
- [ ] **Step 2: Lint, push.** Expected: CI green on stable.
- [ ] **Step 3: PR description.** Cover:
  - what changed, per blueprint;
  - the non-breaking `people_at_home` fields;
  - **how Dan tests on his setup:** the Task 3–5 live checks, run alongside
    the old automation with Dan as the debug copy;
  - rollout: remove the old automation's notify branch after a week of real
    trips;
  - the items still unverified on iOS (from the spec).

  End with the Claude Code attribution line. Mark the PR ready.
