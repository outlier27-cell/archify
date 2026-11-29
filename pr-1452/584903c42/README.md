# Archify PR #1452 visual evidence

Code commit `584903c4206a1a33d5872abefec24e9d4a6757d8`.

Chrome for Testing 158.0.8127.88 on Linux used the synthetic browser fixtures. The Java root captures use 1440 × 900. The duplicate-source capture uses 780 × 720. The other desktop captures use 1500 × 950.

The Java root stays selected after earlier-sorting files are added in both Atlas views. The 3D function keeps its identity after a line shift. The two same-named findings still show lines 2 and 3. The duplicate source highlights the second same-line occurrence. Removing the selected evidence shows the unavailable-selection notice.

Captured and inspected by Codex. The contributor’s personal review is recorded on the PR.

- [duplicate-second-occurrence-expanded.png](duplicate-second-occurrence-expanded.png)
- [unavailable-selection.png](unavailable-selection.png)
- [3d-function-before.png](3d-function-before.png)
- [restored-3d-function.png](restored-3d-function.png)
- [same-name-finding-line-2.png](same-name-finding-line-2.png)
- [same-name-finding-line-3.png](same-name-finding-line-3.png)
- [java-root-before.png](java-root-before.png)
- [java-root-after.png](java-root-after.png)
- [java-root-3d-after.png](java-root-3d-after.png)
