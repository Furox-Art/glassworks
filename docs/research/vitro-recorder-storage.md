---
topic: android
evidence: verified
---

# Can Vitro read the filters HA saved for History and Activity?

**Status (2026-12-12): working.** A hidden GeckoView session can read the same four
preferences as HA's panels before the user has ever opened HA's frontend.
A successful write and readback only establish what the running session sees.

Android 10 (API 29) x86_64 emulator, 2 GB RAM. Glassworks GeckoEngine,
AndroidJUnitRunner, the Vitro parity fake HA and HA frontend 20261125.1.

## Question

Can the native panels apply HA's saved sources on their first query, including on
a cold start and when switching between homes?

## How we got here

Storage belongs to the page's origin. A blank session has no HA origin. Loading
the dashboard would also start the whole frontend. HA's small, public
`/static/icons/favicon-16x16.png` gives Gecko a top-level document on the
right origin without starting the dashboard.

## What we tried

All runs used disposable emulator data and two fake homes (verified 2026-12-12).

1. A blank session produced no HA port in 300 ms. The first test extension,
   with a separate native app name and array messages, also gave no usable
   connection. We changed the name to the helper's `glassworks`, retried the
   handshake and sent the payload as a JSON string together. This run did not
   isolate which change mattered.
2. A test content script on the favicon used a native port in a non-private
   session. It read `historySourceFilters`, `logbookSourceFilters`,
   `historyPickedValue` and `logbookPickedValue` before the first HA load and
   again afterwards. We seeded distinct selections on the two origins. Both
   real panels showed them on a fresh mount. An already mounted panel kept
   its old filters, consistent with HA's `subscribe: false`. A mismatched
   origin was refused. Ten alternating fresh sessions kept the homes separate.
3. We timed the read with the Android elapsed realtime clock across 14
   instrumentation processes. We also read back each changed pair immediately
   and then restarted the process after varying delays.

## Result

| Measurement | Observation |
| --- | --- |
| Cold first read, including startup | Median 1.54 s, range 0.73–2.09 s |
| First read on a second origin in the same process | Median 72 ms |
| A read or a write with readback on an open session | About 1 ms per operation |
| Immediate readback of changed values | Matched in 13 of 13 trials |

Forced process exit at 0 or 2 seconds lost changes in these trials. All seven
changed writes tested with a 6.5 second delay survived. These are observations.
There is no guaranteed flush time. Acknowledgements only cover the running
session.

The shipping read path reuses the existing helper. It needs no script in the
page's JavaScript context. Prewarm in the background and cache by origin. If
a mount cannot get the snapshot promptly, let HA open the original URL.
Never issue a speculative recorder query.

## Opening a panel

A second instrumentation run on the same AVD measured navigation with the
production reader and the parity fixtures. On eight cold opens racing
prewarm, Vitro handed off after a median **251 ms** (250 ms deadline). The
median time from navigation to HA's first updated panel, sampled on an
animation frame, was **3.47 s**, including the handoff. No native query ran.

Across 88 warm opens, median cache lookup was **0.03 ms** and navigation to
the native panel's first draw was **25.4 ms**. The first draw measures the
panel shell. We checked the finished chart or list and the single matching
stream separately. Warm opens used recorded responses. These timings
describe this emulator and fixture. A live home's network latency will vary.

## How to reproduce

The opt-in [RecorderStorageProbe](../../engines/engine-vitro/src/androidTest/java/dev/glassworks/engine/vitro/device/RecorderStorageProbe.kt)
uses the production helper. It reports ten read times from fresh, alternating
sessions and skips without the two ports. It never prints or writes preferences.

On a disposable emulator, run two instances of the parity harness's fake HA
with `startFake` from `tools/vitro-parity/lib/fake.mjs`. Use the pinned
frontend. Install the device parity test APK and set `PORT_A` and `PORT_B`
to the two temporary server ports. On the host, run

```sh
for port in "$PORT_A" "$PORT_B"; do
  "$ADB" -s "$AVD" reverse "tcp:$port" "tcp:$port"
done
"$ADB" -s "$AVD" shell am instrument -w -r \
  -e class dev.glassworks.engine.vitro.device.RecorderStorageProbe \
  -e recorder_probe "$PORT_A,$PORT_B" \
  dev.glassworks.engine.vitro.test/androidx.test.runner.AndroidJUnitRunner
```

Session zero includes startup. Session one is the second origin. Repeat
in a fresh process for each cold sample.

The original write and forced-exit checks are manual. On each fake origin
open HA in the same emulator profile, pick different entities and filters
in each panel and reopen both panels. Check the four JSON values in
Gecko's storage inspector and compare the two panels with their own origin's
values. To test forced exit, change the selection, read it back immediately,
end the process after each delay and compare the next process's first read.
Discard the data image and stop the fake homes when finished.

## Open questions

How long does persistence take on other Android builds and under memory
pressure? A future editor needs to distinguish an in-session response from a
durable save.
