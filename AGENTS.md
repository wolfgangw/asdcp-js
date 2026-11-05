# AS-DCP access library ownership boundary

Expose stored MXF/header/essence evidence faithfully. Decoding an explicit UL
into its defined name or role is metadata decoding; inventing a missing value
from a DCP specification, profile, title, channel count or operational convention
is application policy and must not happen here. Absent stays absent; unknown
stays unresolved. In particular, do not apply ST 429-2 channel defaults here,
even to SMPTE-labelled files. Report the label-set identity and raw descriptor
so the caller can apply its own explicit, provenance-labelled interpretation.

DCP validation, profile applicability, routing assumptions, loudness and UI
belong in the API's consumer. Keep derived application interpretations separate from
stored evidence. Do not move policy into this library merely because a bug or
an existing fallback happens to live here. Add boundary regression tests when
changing descriptors; do not relax them to preserve an incorrect default.
