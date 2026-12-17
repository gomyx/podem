# podem design notes

These design notes explain why podem keeps its angle watch report sorted, small and free of runtime dependencies.

Covers angle watch for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Floating-point rounding makes repeated unit conversion drift, so this case is handled explicitly.
