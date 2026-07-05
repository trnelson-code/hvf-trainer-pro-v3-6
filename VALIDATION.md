# HVF Trainer Pro v3.6 validation

Core functions were replaced directly rather than patched after the fact.

Expected for 15 Flash Check with Stimuli=15 and Seen=12:
- Fixation losses: N/A
- False positives: 0 extra, unless extra responses occurred outside flashes
- False negatives: 3 / 15 missed
- Reliability: 80% accuracy
- Report contains: Missed flashes / FN-like: 3/15

Expected for HVF-style modes:
- FP = response during no-stimulus catch window
- FN = missed bright FN catch stimulus
- Fixation loss = response to blind-spot/fixation catch stimulus
