# kureb design notes

These design notes explain why kureb keeps its centroid trace report sorted, small and free of runtime dependencies.

Covers centroid trace for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Degrees-minutes-seconds strings use several symbol conventions, so this case is handled explicitly.
