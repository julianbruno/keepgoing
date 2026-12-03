# Changelog

## 1.0.1 — Patch (unreleased)

### Fixes

- An explicit `/jb:keepgoing on` now reschedules a provider-reset wait that was cancelled before it ran (Escape, typed input, a UI prompt, or `off`). Previously it reported `the latest usage-limit error was already handled` and scheduled nothing. A failure counts as handled only once its continuation is sent, so a repeated `on` still never sends it twice.
- A weekly usage limit (Claude Bridge `seven_day`) is no longer ignored silently. While Resume is on, the report says `the weekly usage limit is not supported` and suggests `/jb:keepgoing wait`, and the console logs `reason=weekly_usage_limit`. It is still never continued automatically.
- `/jb:keepgoing wait` accepts seconds and more unit spellings, with or without a space: `30s`, `1 seg`, `24 min`, `2 horas`. The limit is still six hours and the number must be a positive whole number.

## 1.0.0 — Initial Keepgoing version (unreleased)

### Commands and migration

- `/jb:keepgoing` is the single command for the `pi-keepgoing` package. Use `on`, `off`, `status`, `now`, or `wait 24m` for continuation; use `inhibit on|off|status` to manage sleep protection without sending a message. Running `/jb:keepgoing` without arguments means `on`.
- **Breaking for earlier development builds:** the old commands have no aliases, and Keepgoing does not import their saved opt-in or pending timers. After removing an earlier installation, restart Pi and run `/jb:keepgoing on` in each session where you want monitoring.

### Recovery and timing

- Resume watches for supported usage-limit errors from Claude Bridge, Anthropic, and OpenAI Codex. It schedules a `Continue` for a known reset plus 90 seconds, within a six-hour window. A warning or an unknown reset does not trigger a retry. Manual waits use the duration you choose instead.
- Claude Bridge reads the reset time and timezone from the provider’s message, including hour-only times. If the buffered reset has already passed by no more than six hours, Keepgoing waits about five seconds before continuing. No city is a default; Pi displays deadlines in its local timezone. See [the same deadline in three cities](docs/commands.md#timezones-and-waits).
- Explicitly enabled monitoring stays on across successive usage windows. Automatic continuation checks the current session, pending work, human decisions, sleep protection, and the five-minute repeat guard. Keep Pi open: exiting or reloading cancels pending timers.

- Exhaustion is recognized only in its exact known form, and anything else schedules nothing. Claude Bridge accepts just the optional `Error:` prefix, the optional `five_hour` header, the exhaustion sentence and `· resets <time> (<Area/City>)`. Codex and Anthropic reports are rejected if they mention a count, a unit such as requests or messages, remaining capacity, a warning or a condition, or a question. A stated reset days, weeks or months away, on a named weekday, `next week`, `tomorrow`, or six or more hours away also schedules nothing. After `try again`, `resets` or `available again`, only `later`, a duration under six hours, a clock time or an absolute instant is accepted, and an explicit instant Keepgoing cannot use is never replaced by the usage API’s five-hour reset. A Bridge reset must be written as `resets 4pm (Area/City)` or `resets 4:30pm (Area/City)`. Extra advice and even `0 requests remaining` now schedule nothing; use `/jb:keepgoing wait` in those cases.
- `wait 24m` started while Resume is off sends one `Continue` and leaves Resume off afterwards. An explicit `on` keeps monitoring. `off` also aborts any quota lookup in progress.

### Consent and privacy

- Resume consent belongs to the Pi session file that granted it: a fork or copied session never inherits `on`. An aborted turn is never resumed, even after reload, navigation, or loss of sleep protection.
- Unrecognized limit errors log only the provider and a fixed reason. `KEEPGOING_DEBUG=1` adds fixed diagnostic labels; the provider's error text is never printed.
- The uninstallers remove only the exact personal registration for this checkout and refuse when another registration, link, or managed install points to it. The checkout's files are never deleted.

### Status and sleep protection

- `status` shows whether Resume is monitoring, waiting, or off without querying the provider. It reports the local deadline and countdown for a pending wait, or the reason nothing was scheduled. `Last continuation at` records when Keepgoing submitted a message to Pi, not whether the model completed a turn.
- While waiting, the status bar shows only the countdown (`keepgoing ⏳ resumes in 24m`). Escape still cancels. Manual sleep protection is independent of Resume: it can keep the computer awake while the screen sleeps or locks normally.

### Installation and documentation

- Added Bash and PowerShell checkout installers and uninstallers, with preview and Pi-home selection. Resume reports and checkout actions show the package version. See [installation and removal](docs/install.md).
- Added the [Keepgoing guide](WHY-KEEPGOING.md) and illustrated command examples. The MIT-licensed package includes runtime files, documentation, and checkout helpers; it excludes tests and internal development notes.
