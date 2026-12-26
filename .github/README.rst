Windows Terminal: Draggable Splits
=================================

This unofficial fork of `Microsoft Windows Terminal <https://github.com/microsoft/terminal>`_ adds mouse controls for resizing and creating split panes.

* **Resize a split:** Drag the divider between two panes.
* **Create a split:** Drag a tab from another Terminal window onto the pane area. The drop position determines the split direction relative to the focused pane.
* **Move a tab without splitting:** Drop it on the destination window's tab strip instead.

Cross-window dragging requires both windows to run in the same Terminal process.

Status
------

This is a source-only fork based on upstream commit ``7fc12cf949a1``. The published changes have not been built or tested together as a standalone fork. No installer or prebuilt binaries are provided.

See the `upstream documentation <https://github.com/microsoft/terminal/tree/7fc12cf949a148277dd6a7fdbec3d0302b125570>`_ for build instructions. The original MIT license is included in ``LICENSE``.
