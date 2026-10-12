# Contributing

Contributions are welcome in software, electronics, firmware, CAN analysis, testing and documentation. Careful photographs, measured observations and reproducible negative results are useful even without programming experience.

## Good first contributions

- Improve setup and troubleshooting documentation.
- Test missing, stale, offline and replay behaviour.
- Add regression fixtures using synthetic or properly redacted captures.
- Document a specific Ultra Bee specimen and its interfaces.
- Review a protected passive logger design and measure power behaviour.
- Develop the planned firmware against the documented capture contract.

## Software workflow

Keep changes focused and open a pull request explaining the problem, resulting behaviour and checks performed. From `app`:

```sh
python -m unittest discover -s tests -v
node --check dist/app.js
python tools/build_preview.py
```

Regenerate `OPEN-BEE-LINK.html` after changing dashboard assets. Include relevant regression coverage and demonstrate correct missing/stale states. The existing suite has 18 passing tests.

Local models through OpenCode and LM Studio can help with bounded coding tasks, but output needs independent review and actual test results. The capture-overview draft required substantive corrections; model prose alone was insufficient. See [local development notes](https://github.com/treveansalt/project-bee-link/blob/main/app/LOCAL-DEVELOPMENT.md).

## Evidence for a signal proposal

Include specimen scope, capture point, logger setup, time base, identifier and standard/extended flag, DLC, byte/bit positions, byte order, signedness, scaling, units and timing. Supply independent reference readings, example frames and counterexamples.

Separate observations, inferred meanings and unknowns. Do not publish guessed AI-generated mappings as verified signals. Receiver confidence labels do not independently certify measurements.

## Privacy and reuse

Remove VINs, serials, tokens, Wi-Fi credentials and home or ride locations before publishing. Share other people’s captures only with their permission. Do not commit real logs or database files.

Licensing is still pending. The public code should not be described as carrying a selected open-source licence until one is added. Cite sources and confirm permission for third-party material.

This telemetry release excludes protection bypasses, tuning, battery revival and hazardous fault experiments. Active vehicle features would require a separate design and review.

[Contribution policy](https://github.com/treveansalt/project-bee-link/blob/main/CONTRIBUTING.md) · [Issues](https://github.com/treveansalt/project-bee-link/issues)