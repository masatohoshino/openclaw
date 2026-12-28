# Proof: the Mac's shared location with Precise location off

Pull request: https://github.com/openclaw/openclaw/pull/234289

Tested at `9a64e6ebf3367f51074755da3abdf3a3f3b786c3` (base `upstream/main` `07ca9f201b9efbaeeaabc1221d5b1e320f804f83`).

What ran for real: the Mac app packaged from each commit with `scripts/package-mac-app.sh`, on a MacBook Air (M1) with macOS 27.3 and the macOS location permission granted; a throwaway local Gateway built from the base; `openclaw nodes location get --json`. Only the agent run used a local mock model.

The position was never printed or saved. The script keeps it in memory and prints `accuracyMeters`, `isPrecise`, which optional fields are present, and `onGrid`: whether the position lies on this PR's 0.02° grid.

## Precise location changes while a request waits

`secondsAfterAppAskedMacOS` comes from macOS's own log: when the app called `requestLocation`, when the setting changed, and when the position arrived. `waitingRequest` is the answer to the request that was outstanding across the change (`--accuracy precise`).

Before (base):

```text
{"direction":"on-to-off","preciseAtRequest":true,"preciseAfterChange":false,"secondsAfterAppAskedMacOS":{"settingChanged":0.32,"positionArrived":1.05},"waitingRequest":{"accuracyMeters":40,"isPrecise":true,"onGrid":false,"hasAltitude":false,"hasSpeed":false,"hasHeading":false}}
{"direction":"off-to-on","preciseAtRequest":false,"preciseAfterChange":true,"secondsAfterAppAskedMacOS":{"settingChanged":0.32,"positionArrived":1.08},"waitingRequest":{"accuracyMeters":40,"isPrecise":true,"onGrid":false,"hasAltitude":false,"hasSpeed":false,"hasHeading":false}}
```

After (this PR):

```text
{"direction":"on-to-off","preciseAtRequest":true,"preciseAfterChange":false,"secondsAfterAppAskedMacOS":{"settingChanged":0.33,"positionArrived":1.05},"waitingRequest":{"accuracyMeters":2000,"isPrecise":false,"onGrid":true,"hasAltitude":false,"hasSpeed":false,"hasHeading":false}}
{"direction":"off-to-on","preciseAtRequest":false,"preciseAfterChange":true,"secondsAfterAppAskedMacOS":{"settingChanged":0.33,"positionArrived":1.06},"waitingRequest":{"accuracyMeters":2000,"isPrecise":false,"onGrid":true,"hasAltitude":false,"hasSpeed":false,"hasHeading":false}}
```

| Direction | Base, waiting request | This PR, waiting request | This PR, new request after the change |
| --- | --- | --- | --- |
| on to off | 3/3 exact, 40 m, `isPrecise: true` | 3/3 on the grid, 2,000 m, `false` | 3/3 on the grid, 2,000 m, `false` |
| off to on | 3/3 exact, 40 m, `true` | 3/3 on the grid, 2,000 m, `false` | 3/3 exact, 43 m, `true` |

How the request was kept waiting: macOS answered within 12 to 26 ms in the 12 requests timed from its log, too fast to change a setting in between. The script pauses the app process (`SIGSTOP`) right after the app has asked macOS for a position, changes the setting, and resumes the app (`SIGCONT`). The app, the request and the position are real and the app's code is unchanged. A try counts only when the log shows request, change, arrival in that order; 12 of 23 tries did, and in the others the pause came too early or too late.

A paused app cannot take a click, so these changes wrote the app's stored setting directly. That the switch in the app changes the same setting was checked separately, with this PR's build:

| Switched in the app's Permissions page | Stored setting | `--accuracy precise` |
| --- | --- | --- |
| on (and confirmed in the app's dialog) | on | 3/3 exact, 43 m, `isPrecise: true` |
| off | off | 3/3 on the grid, 2,000 m, `false` |

## Precise location unchanged

Before (base), Precise location off:

```text
{"request":"--accuracy precise","run":1,"accuracyMeters":40,"isPrecise":true,"onGrid":false}
{"request":"no --accuracy","run":1,"accuracyMeters":40,"isPrecise":true,"onGrid":false}
{"request":"--accuracy precise --max-age 600000","run":1,"accuracyMeters":40,"isPrecise":true,"onGrid":false}
{"check":"answer with Precise off compared with the exact position","movedMoreThan100m":false,"within2000m":true}
```

After (this PR), Precise location off:

```text
{"request":"--accuracy precise","run":1,"accuracyMeters":2000,"isPrecise":false,"onGrid":true}
{"request":"no --accuracy","run":1,"accuracyMeters":2000,"isPrecise":false,"onGrid":true}
{"request":"--accuracy precise --max-age 600000","run":1,"accuracyMeters":2000,"isPrecise":false,"onGrid":true}
{"check":"answer with Precise off compared with the exact position","movedMoreThan100m":true,"within2000m":true}
```

All runs, as answers received / requests sent:

| Precise location | Request | Base | This PR |
| --- | --- | --- | --- |
| off | `--accuracy precise` | 3/3: 40 m, `true` | 3/3: 2,000 m, `false` |
| off | `--accuracy precise --max-age 600000` | 3/3: 40 m, `true` | 3/3: 2,000 m, `false` |
| off | no `--accuracy` | 1/7: 40 m, `true` | 3/3: 2,000 m, `false` |
| off | no `--accuracy`, `--max-age 600000` | 1/3: 40 m, `true` | not run |
| off | no `--accuracy`, right after a `precise` request | 3/3: 40 m, `true` | not run |
| off | agent's `nodes` tool, asks for `precise` | 1/1: the model received 40 m, `true` | 1/1: the model received 2,000 m, `false` |
| on | the three command line requests, 3 runs each | 9/9: 40 m, `true` | 9/9: 43 m, `true` |

The 8 unanswered requests on the base ended without a position (`LOCATION_TIMEOUT` where the error was recorded). The two builds were measured some hours apart, and this PR does not change what the app asks macOS for, so the full rows for this PR are not an improvement it makes.

## Not covered

- Altitude, speed and heading on a real device: macOS gave none on this Mac with either build. That they are left out is shown only by the test `location get shares an exact fix only while precise location is on`.
- A click on the switch at the very moment a request waits (see above).
- Turning Location access itself off while a request waits. The app reads that setting once, at the start of the request, so the answer is still sent. The base does the same, and this PR does not change it. This was read from the code, not run.
- A moving Mac. A position that macOS itself reports as coarse or invalid is covered only by the test.
