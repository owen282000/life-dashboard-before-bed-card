<p align="center">
  <img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/readme-icon.png" alt="Life Dashboard icon" width="128" height="128">
</p>

<h1 align="center">Life Dashboard Before Bed Card</h1>

<p align="center">
  <b>The last hour before sleep on your Home Assistant dashboard.</b><br>
  How long the screen was on before you fell asleep, next to the night that followed, for the last seven nights on one timeline.
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=owen282000&repository=life-dashboard-before-bed-card&category=plugin"><img src="https://img.shields.io/badge/Marketplace-Listed-41BDF5" alt="Listed in the Home Assistant Marketplace"></a>
  <a href="https://github.com/owen282000/life-dashboard-before-bed-card/releases/latest"><img src="https://img.shields.io/github/v/release/owen282000/life-dashboard-before-bed-card?label=Release&color=30b77e" alt="Latest release"></a>
  <a href="https://www.home-assistant.io/"><img src="https://img.shields.io/badge/Home%20Assistant-2026.3%2B-41BDF5" alt="Home Assistant 2026.3 or newer"></a>
  <a href="https://github.com/owen282000/life-dashboard-before-bed-card/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/owen282000/life-dashboard-before-bed-card#install"><b>Install</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/owen282000/life-dashboard-before-bed-card#configure">Configure</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/owen282000/life-dashboard-before-bed-card#works-with-any-sensor">Sensors</a>
  &nbsp;·&nbsp;
  <a href="https://owen282000.com/life-dashboard/">Website</a>
</p>

<!-- life-dashboard:nav -->
<p align="center">
  <sub>Life Dashboard: <a href="https://github.com/owen282000/life-dashboard-companion-app">Android app</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-companion-app-ios">iPhone app</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-ha">Home Assistant integration</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-stack">Grafana stack</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-sleep-card">Sleep card</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-screen-time-card">Screen time cards</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-year-card">Year card</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-activity-card">Activity card</a> &nbsp;·&nbsp; <b>Before bed card</b></sub>
</p>
<!-- /life-dashboard:nav -->

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/readme-hero-phone-light.png">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/readme-hero-phone.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/readme-hero-light.png">
    <img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/readme-hero.png" alt="The card: 50 minutes of screen in the last hour before sleep, 6h 52m asleep, seven nights as rows on a timeline, and a table of the last 30 nights" width="560">
  </picture>
  <br><sub>Sample data from a made-up phone. Each row runs from 21:00 to 09:00 with the screen-on moments, the last hour before sleep shaded and the night as a bar. The table sets 12 calm evenings against 18 others.</sub>
</p>

The card reads two sensors: one that knows when you slept, and one that knows when the screen was on. It shows what your evenings and nights looked like. It doesn't diagnose anything, give advice or score you.

With the [Life Dashboard app](https://github.com/owen282000/life-dashboard-companion-app) and its [integration](https://github.com/owen282000/life-dashboard-ha), one app on your phone brings both: the night from any watch that writes to Health Connect or Apple Health, as the time actually asleep, and your Android phone's use per quarter of an hour next to it, with the apps. That gives the card exact minutes and the apps of the last hour.

<a href="https://play.google.com/store/apps/details?id=com.owen282000.lifedashboard&referrer=utm_source%3Dgh-beforebed-readme%26utm_medium%3Dreadme"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="60" align="middle"></a>

The card also works without the app. On Android, Home Assistant's Companion app has both sensors, and [Works with any sensor](#works-with-any-sensor) lists what else you can use.

## What you get

- **The last hour before sleep.** The minutes of screen in the hour before you fell asleep, and how long you slept after it. Make the hour 30 or 90 minutes if that fits you better.
- **The apps of that hour.** With the Life Dashboard app on Android, the apps you had in front before you fell asleep, each with its minutes.
- **Seven nights on one timeline.** A row per night along the evening's clock: when the screen was on, the last hour shaded, and the night as a bar. Tap a night to see its numbers.
- **The last 30 nights, side by side.** Evenings with little screen against the others: how many of each, when you fell asleep on average and how long you slept. It only shows when both groups have five nights, and it never says one caused the other.
- **Honest about what it knows.** A number that is an estimate is marked with `~` and drawn as a shaded band. A night from before the history began shows a dash, not zero.
- **Your locale and theme.** English, Arabic, Chinese, Dutch, French, German, Hindi, Italian, Japanese, Portuguese and Spanish, your time format and time zone, and the colors of your theme in light and dark.

## Install

### What you need

- **Home Assistant 2026.3 or newer.**
- **Two sensors**: one for the night and one for the screen. The Life Dashboard app brings both; without it they often come from two different apps. [Works with any sensor](#works-with-any-sensor) lists what you can use for each.
- **An Android phone for the screen.** An iPhone can't supply it: iOS has no API that lets an app read screen time. The night can come from an iPhone or from any watch.
- **Both sensors in the recorder.** The card reads their history from your own Home Assistant. The seven nights on the timeline need 8 days of it, which the default of 10 days covers. The table of the last 30 nights needs 31 days, so set [`purge_keep_days`](https://www.home-assistant.io/integrations/recorder/#purge_keep_days) to 31 or more if you want it. Life Dashboard's screen time timeline is the exception: it keeps its own 31 days, so with it only the sleep sensor needs the recorder.

### Through the Home Assistant Marketplace

In **Settings > Marketplace** (HACS before Home Assistant 2026.11), search for **Life Dashboard Before Bed Card** and download it. The button opens it in your Home Assistant straight away:

[![Open your Home Assistant instance and open this repository in the Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=owen282000&repository=life-dashboard-before-bed-card&category=plugin)

If the search finds nothing, your Home Assistant has not refreshed its list yet. Until it does, add the repository yourself: the three dots, **Custom repositories**, and `https://github.com/owen282000/life-dashboard-before-bed-card` as the type **Dashboard**.

On storage mode dashboards the resource is registered for you. If your dashboards are in YAML mode, add it yourself:

```yaml
lovelace:
  resources:
    - url: /hacsfiles/life-dashboard-before-bed-card/life-dashboard-before-bed-card.js
      type: module
```

### By hand

Copy `dist/life-dashboard-before-bed-card.js` into the `www` folder of your Home Assistant configuration and add it as a resource of the type JavaScript module with the URL `/local/life-dashboard-before-bed-card.js`.

### Is it working?

Refresh the browser after downloading, or the dashboard says "Custom element doesn't exist: life-dashboard-before-bed-card". Then [add the card](#configure). You should now see last night at the top, with the minutes of screen before it, and a row for each night your sensors have history for.

If it stays empty, the card says why:

- **Sensor not found**: the entity in the card doesn't exist. The **Interactive** sensor of Home Assistant's Companion app is off until you switch it on under Manage sensors.
- **No nights yet**: the sleep sensor has no night with a start and an end in its history. A sensor you only just added gets its first night after you next sleep.
- **A dash where the minutes should be**: the screen sensor's history doesn't reach back to that night. The rows fill up night by night, so a new sensor needs a week for the whole timeline.
- **A `~` before the minutes and no apps**: the card reads a day total and estimates. With Life Dashboard, pick `screen_time_timeline` as the screen sensor. If your phone has no such sensor, the app or the integration is older than the release that brings it.

## Configure

Add the card from the card picker, which has a visual editor, or in YAML:

```yaml
type: custom:life-dashboard-before-bed-card
sleep_entity: sensor.your_phone_last_sleep_asleep
screen_entity: sensor.your_phone_screen_time_timeline
```

That is the setup with the Life Dashboard app. The card picker fills in both sensors when it finds them: Life Dashboard's screen time timeline first, then a screen on/off sensor, then a day total. [A setup without the app](#works-with-any-sensor) is further down.

| Option | Required | Description |
| --- | --- | --- |
| `type` | yes | `custom:life-dashboard-before-bed-card` |
| `sleep_entity` | yes | A sensor that knows when you slept, see the [sensors for the night](#works-with-any-sensor) |
| `screen_entity` | yes | A sensor that knows when the screen was on, see the [sensors for the screen](#works-with-any-sensor) |
| `wake_entity` | no | The wake-up time, when `sleep_entity` is a timestamp of the bedtime |
| `title` | no | Instead of "Before bed" |
| `window` | no | Minutes before sleep that count, 15 to 180, 60 by default |
| `nights` | no | Nights on the timeline, 3 to 14, 7 by default |
| `threshold` | no | Under this many minutes an evening counts as calm, 15 by default |
| `compare` | no | `false` hides the table of the last 30 nights |
| `start_attribute`, `end_attribute` | no | The names of the attributes with the night's start and end, when they are not `start` and `end` |

Language, time format and time zone follow your Home Assistant profile.

## Works with any sensor

**For the night**, any of these:

- **Life Dashboard**: `sensor.your_phone_last_sleep_asleep`, on Android and iPhone, from any watch or app that writes sleep to Health Connect or Apple Health.
- **Home Assistant's Companion app on Android**: `sensor.your_phone_health_connect_sleep_start` with `sensor.your_phone_health_connect_sleep_end` as the `wake_entity`, or `sensor.your_phone_health_connect_sleep_duration` on 2026.11.1 or newer.
- **A sensor that is on while you sleep**: a bed sensor, Sleep as Android, or an `input_boolean` you switch yourself.
- **A sensor of your own** with the night's start and end as attributes, or two timestamp sensors for the bedtime and the wake-up.

**For the screen**, any of these:

- **Life Dashboard's screen time timeline**: `sensor.your_phone_screen_time_timeline`, from the Android app. It holds the minutes of use per quarter of an hour and per app, so the card shows exact minutes and the apps of the last hour. See [the full version](#gets-more-with-the-life-dashboard-app) for which releases have it.
- **A sensor that is on while the screen is on.** On Android that is `binary_sensor.your_phone_interactive` of Home Assistant's Companion app: switch on **Interactive** under Settings, Companion app, Manage sensors. It reports the moment the screen goes on or off, so the card is exact to the minute. It knows when the screen was on, not which apps, and a lit lock screen counts as use.
- **A sensor that counts today's screen time**, such as Life Dashboard's `sensor.your_phone_screen_time_today` or `history_stats`. It has no time of day, so the card estimates: the minutes that came in between two updates were used somewhere between them. With a sync every hour that is rough; set the screen time sync in the Life Dashboard app to 15 minutes to make it closer.
- **A sensor of your own** with a `slots` attribute in the timeline's shape: a list of `start`, `minutes` and optionally `apps`, with `slot_minutes` next to it.

A setup with only Home Assistant's Companion app:

```yaml
type: custom:life-dashboard-before-bed-card
sleep_entity: sensor.your_phone_health_connect_sleep_start
wake_entity: sensor.your_phone_health_connect_sleep_end
screen_entity: binary_sensor.your_phone_interactive
```

**An iPhone** has no screen sensor: iOS has no API that lets an app read screen time, so neither Life Dashboard nor Home Assistant's Companion app can offer one. The card needs an Android phone for the screen; the night can come from anywhere.

## Gets more with the Life Dashboard app

The app is on [Google Play](https://play.google.com/store/apps/details?id=com.owen282000.lifedashboard&referrer=utm_source%3Dgh-beforebed-readme%26utm_medium%3Dreadme) as Health Data for Home Assistant, for €4.99 (US$4.99) once. Other ways to install: the same app is free as an APK [on GitHub](https://github.com/owen282000/life-dashboard-companion-app#install) and on [F-Droid](https://f-droid.org/packages/com.owen282000.lifedashboard/).

With the app and the [integration](https://github.com/owen282000/life-dashboard-ha), one app on your phone gives the card everything it can show:

- **The night from your watch**, on Android and iPhone, with the time actually asleep instead of the time in bed.
- **Exact minutes of the last hour.** The Android app sends your phone's use per quarter of an hour, and the integration keeps it in one sensor on the phone's device, `sensor.your_phone_screen_time_timeline`. The card counts the minutes of the last hour from it, so the number has no `~` and nothing is called an estimate.
- **Which apps in that last hour.** Every quarter of an hour carries its apps, so the card shows the apps you had in front before you fell asleep, each with its minutes.
- **A month of evenings that doesn't lean on the recorder.** The integration keeps the timeline itself for 31 days: the last eight days whole, with the apps, and of older days the three hours before each night, with the minutes and without the apps. The card reads the screen from the sensor and not from its history, so the screen side of the last 30 nights is there however many days your recorder keeps. The nights still come from the sleep sensor's history, so that sensor needs its 31 days.
- **Your choice of apps holds here too.** An app you leave out of **Apps to send** in the app is in no quarter of an hour, since it never reaches Home Assistant. Its time still counts in the total of that quarter, so the minutes of the last hour can be more than the apps under them add up to.
- **Picked for you.** The card picker chooses the timeline on its own when your Home Assistant has one.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/apps-light.png">
    <img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/apps-dark.png" alt="The card with Life Dashboard's screen time timeline: 47 minutes on the phone in the last hour before sleep, and under it YouTube, Instagram and WhatsApp with their minutes" width="560">
  </picture>
  <br><sub>Sample data from a made-up phone, read from the screen time timeline. The apps under the numbers are those of the last hour before sleep.</sub>
</p>

The timeline comes with version 1.35.0 of the Android app and version 1.7.0 of the integration, and needs both. It is for Android: an iPhone has no screen time to send.

### With an older version of the app

If Life Dashboard already sends your screen time, the card also works with `sensor.your_phone_screen_time_today` as it is. That sensor has a total per day and no time of day, so the card estimates where the minutes were, from how the total grew between syncs. It finds the phone's sync times and yesterday's total on its own to place them, marks every number with `~` and says the numbers are estimated.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/estimate-light.png">
    <img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/estimate-dark.png" alt="The same card with Life Dashboard's screen time today: minutes marked with a tilde and the phone's use drawn as shaded bands between syncs" width="560">
  </picture>
  <br><sub>Sample data, estimated from a day total that syncs once an hour. The footer of the card says the numbers are estimated.</sub>
</p>

[The design](https://github.com/owen282000/life-dashboard-before-bed-card/blob/main/docs/design.md) has the details of both.

## Colors

The colors are CSS variables, so a theme can set them.

| Variable | Default |
| --- | --- |
| `--life-dashboard-before-bed-screen` | `#a86a00`, `#f7c56c` on a dark theme |
| `--life-dashboard-before-bed-sleep` | `#5b4bc4`, `#a99bfa` on a dark theme |
| `--life-dashboard-before-bed-calm` | the theme's `--success-color` |

## Part of Life Dashboard

This card sits on top of Life Dashboard's other parts, and you only install the ones you need. More at [owen282000.com/life-dashboard](https://owen282000.com/life-dashboard/).

<p align="center">
  <b>On your phone</b><br>
  <a href="https://github.com/owen282000/life-dashboard-companion-app"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/android-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/android-dark.png" alt="Android app: Health Connect and screen time, on Google Play and F-Droid" width="150"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-companion-app-ios"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/ios-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/ios-dark.png" alt="iPhone app: Apple Health and your watch, on the App Store" width="150"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/owen282000/life-dashboard-protocol"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/wire-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/wire-dark.png" alt="Life Dashboard Protocol" width="195"></picture></a><br>
  <sub>one open, signed payload, so anything can receive it</sub>
</p>

<p align="center">
  <b>Where the data goes</b><br>
  <a href="https://github.com/owen282000/life-dashboard-ha"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/ha-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/ha-dark.png" alt="Home Assistant: the integration, with sensors and all your history, in the Marketplace (HACS)" width="150"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-stack"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/stack-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/stack-dark.png" alt="Grafana stack: Postgres, dashboards and MCP, with Docker" width="150"></picture></a>
  <a href="https://owen282000.com/life-dashboard/health-connect-webhook/"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/own-server-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/own-server-dark.png" alt="Your own server: any webhook, or MQTT, guide on owen282000.com" width="150"></picture></a>
</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/bracket-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/bracket-dark.png" alt="" width="560"></picture><br>
  <sub>Cards and add-ons for Home Assistant</sub><br>
  <a href="https://github.com/owen282000/life-dashboard-sleep-card"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/chip-sleep-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/chip-sleep-dark.png" alt="Sleep card: one night, stage by stage" width="78"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-screen-time-card"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/chip-screen-time-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/chip-screen-time-dark.png" alt="Screen time cards: today, the week and the family" width="114"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-year-card"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/chip-year-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/chip-year-dark.png" alt="Year card: a year of any sensor, one square a day" width="71"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-activity-card"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/chip-activity-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/chip-activity-dark.png" alt="Activity card: daily goals, the week and your streak" width="89"></picture></a>
  <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/chip-before-bed-here-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/chip-before-bed-here-dark.png" alt="Before bed card, you're here: your phone in the last hour before sleep" width="191"></picture>
  <a href="https://github.com/owen282000/life-dashboard-wake"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/chip-wake-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-before-bed-card/main/docs/family/chip-wake-dark.png" alt="Wake light: your lights as a wake-up light, with its own card" width="105"></picture></a>
</p>

## Privacy

The card reads the sensors you chose and asks your own Home Assistant for their history. It makes no other requests, has no telemetry or analytics, and there's no server of mine in the path.

<!-- life-dashboard:built -->
## How this is built

Life Dashboard is a one-person project, and [Claude Code](https://claude.com/claude-code) writes a large part of the code. I decide what gets built, read every change before it is merged, and test it on my own phones and Home Assistant before a release. Automated checks run on every pull request, and the [AI policy](https://github.com/owen282000/life-dashboard-companion-app/blob/main/AI_POLICY.md) explains what the AI does and what I check.
<!-- /life-dashboard:built -->

## Documentation

- [Changelog](https://github.com/owen282000/life-dashboard-before-bed-card/blob/main/CHANGELOG.md)
- [Where the numbers come from](https://github.com/owen282000/life-dashboard-before-bed-card/blob/main/docs/design.md), with how the estimate works
- [The Health dashboard](https://github.com/owen282000/life-dashboard-ha/blob/main/docs/dashboard.md) of the integration, to put this card on

## Help and contributing

Bugs go to [issues](https://github.com/owen282000/life-dashboard-before-bed-card/issues) here. Questions go to the integration's [Discussions](https://github.com/owen282000/life-dashboard-ha/discussions). No GitHub account? Use the [feedback board](https://owen282000.com/life-dashboard/feedback/), which needs no account. Everything on it is public, so leave out health data, logs and webhook URLs.

Pull requests are welcome, see [CONTRIBUTING](https://github.com/owen282000/life-dashboard-before-bed-card/blob/main/CONTRIBUTING.md). The card is one JavaScript file with no dependencies and no build step. Security problems go through a [private advisory](https://github.com/owen282000/life-dashboard-before-bed-card/security/advisories/new).

## Support the project

Stars, shares and good bug reports all help. If you want to chip in for the evenings that go into it, there's [Ko-fi](https://ko-fi.com/owen282000). The card stays free and open source (MIT) either way.

MIT licensed. See [LICENSE](https://github.com/owen282000/life-dashboard-before-bed-card/blob/main/LICENSE).

<!-- life-dashboard:footer -->
<p align="center">
  <sub>Made by <a href="https://github.com/owen282000">Owen Vogelaar</a> for the self-hosting and quantified self crowd.</sub><br>
  <sub>Google Play and the Google Play logo are trademarks of Google LLC.</sub><br>
  <sub>Apple, the Apple logo and App Store are trademarks of Apple Inc.</sub>
</p>
<!-- /life-dashboard:footer -->
