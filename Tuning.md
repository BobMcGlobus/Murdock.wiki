# Tuning recognition

All knobs live in the Web UI's Settings tab (collapsible sections) and
take effect live — no restarts.

## Verify threshold

The core decision: maximum cosine **distance** for a match (0 =
identical, default **0.30**). Lower = stricter (more false rejects),
higher = looser (more false accepts).

**Don't tune by feel** — use **"Suggest from log"** next to the
threshold field. It analyses the recognition log: distances of accepted
matches (your voice) vs. best distances of blocked/unknown utterances
(strangers, TV), and proposes the midpoint of the gap between the
genuine 95th percentile and the impostor 5th percentile. If the
distributions overlap it says so — that usually means a speaker needs
more/better samples, not a different threshold.

### Per-satellite overrides

A noisy kitchen needs a looser threshold than a quiet study. Once
[satellite identification](MQTT-Integration#satellite-identification) is
set up, every satellite appears under **Per-satellite thresholds** with
its own override. Two satellites in the same room are tuned separately
(the entity id, not the room, is the key).

## Adaptive speaker extraction

When an utterance contains more than one voice (you + TV, or two
people), a single whole-clip embedding blends them and drifts toward
"unknown". Extraction (default **on**) splits the utterance into speech
regions, scores each against the enrolled speakers at the stricter
`extraction threshold` (default **0.25**), keeps only the dominant
speaker's regions, and verifies that clean concatenation at the normal
threshold. Single-region utterances skip all of it — no added latency.

## Confidence calibration

The confidence reported to HA is a **calibrated probability** (Platt
scaling), fitted automatically from your enrollments: genuine pairs are
each sample vs. its speaker's leave-one-out centroid, impostor pairs are
cross-speaker distances. It refits in the background on enrollment
changes. Gating still uses the distance threshold — calibration only
makes the *reported* confidence meaningful (and is the groundwork for
context fusion).

## Media-aware gating

While a TV/radio plays in the active satellite's room, Murdock tightens
the threshold so TV voices don't sneak through:

1. Set up the [media context automation](MQTT-Integration#media-context--one-automation-for-everything).
2. By default, any playing source in the satellite's room tightens by
   the global boost (0.05).
3. **Media restrictions (per satellite × source)** refines that: per
   (satellite, media player) pair, set how much that source tightens —
   e.g. living-room TV → living-room satellite `0.15`, bedroom radio →
   `0` (no effect). The strongest playing source wins; an explicit `0`
   disables a source for that satellite.

There's also a spectral **liveness gate** (min liveness score, default
0.35) that rejects obviously-played-back audio before embedding.

## Quality-score weights

The composite sample-quality score (speech ratio, SNR, liveness,
embedding consistency, centroid fit) drives auto-enroll's smart
replacement. The component weights are tunable under **Sample quality
(advanced)** — defaults are sensible; touch only if your environment
skews one component (e.g. a permanently noisy room tanking SNR).
