# Error Review

## Method
Inspected 15 GroupKFold misclassified recordings using their time-domain waveforms and frequency spectra.

## Observations

- Belt-slip was the largest source of errors (8 of the 15 inspected cases).
- Several belt-slip recordings were predicted as normal, suggesting that speed variation was not sufficiently captured by the current features.
- Normal recordings were sometimes predicted as bearing wear, possibly due to high-frequency vibration or transient noise.
- Misalignment recordings predicted as normal may have lacked a consistently dominant 2x running-speed component.
- Bearing-wear recordings predicted as normal may have had weak or inconsistent high-frequency signatures.

## Main Error Pattern
The model struggles most to distinguish belt-slip from normal operation. This is consistent with the low belt-slip recall in grouped cross-validation.

## Limitations
Only 15 misclassified recordings were inspected. Visual signal inspection is useful for identifying possible patterns, but does not establish the physical cause of each error.
