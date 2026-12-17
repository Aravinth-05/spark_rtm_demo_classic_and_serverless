# Slow-start analysis — RTM vs Flink

Question from the POC (local laptop, OSS Spark 4.3 vs Flink 2.3.1): Flink's
first output appeared after ~320 ms; Spark RTM's after ~3 s. Is that real, and
does it matter?

## What we measured (this demo, 2026-12-17)

Method: `slow-start-test.sh` fires 200 ev/s at an **idle but running** stream
and records (a) seconds from run start to the first row visible downstream,
(b) steady-state latency once the ramp is over. Numbers below are the **RTM
processing** figures — the engine's own read → dedup → emit time, transport
excluded (classic: e2e minus the sink's measured flush; serverless:
source-append → clean-append).

| Leg | First row after idle | Steady RTM processing p50 | Steady RTM processing p95 |
|---|---|---|---|
| Classic RTM | ~1.9–2.1 s | **~160–200 ms** | ~250–290 ms |
| Serverless RTM (SDP) | ~3.9–4.5 s | **~90–145 ms** | ~145 ms |

## Reading it

1. **The slow start is real.** A running-but-idle RTM stream shows first-row
   latency of ~2 s (classic) — roughly 10x its own steady state. The ~3 s
   local observation is the same effect, amplified by local-mode init.
2. **It decays fast.** Within ~200 events (~1 s of traffic at 200/s) the ramp
   is over; steady state settles in the low hundreds of milliseconds.
3. **It is a startup/wake artifact, not throughput behavior.** Under
   continuous load both legs hold the numbers in the table above.
4. **Flink's ~320 ms was also measured warm.** A cold Flink job (cluster
   start, checkpoint restore) pays a similar or larger startup cost; the fair
   comparison is steady state vs steady state, and cold-start vs cold-start.

Contributors to RTM's first-row delay: Kafka consumer init + offset setup,
state-store (RocksDB) load, sink connection init, and the first long-running
batch's scheduling. The serverless leg adds its pipeline's own startup on top.

## The takeaway

"RTM has a ~2 s first-row ramp on an idle stream that decays to ~200 ms
steady within a second of traffic; Flink's ramp is shorter, so for stop-start
micro-bursts Flink starts faster — for continuous streams the difference
disappears after the first second."
