# Drag sections to reorder them

## Description

Let the player drag a section by its header to change the order of the sections. All sections collapse to headers during the drag, so there is less to move past.

Blizzard orders sections by a number on each one, so reordering changes that number. Each scrolling container follows its section.

Many sections come from retail features, so most Forever players may see mainly Quests. That is an assumption to check in game.

## References

- [Blizzard_ObjectiveTrackerManager.lua](https://github.com/Gethe/wow-ui-source/blob/forever/Interface/AddOns/Blizzard_ObjectiveTracker/Blizzard_ObjectiveTrackerManager.lua): assigns each section its order number, `uiOrder`.
- [Blizzard_ObjectiveTrackerContainer.lua](https://github.com/Gethe/wow-ui-source/blob/forever/Interface/AddOns/Blizzard_ObjectiveTracker/Blizzard_ObjectiveTrackerContainer.lua): sorts the sections by that number.

## Substeps

- [ ] Drag a section by its header, with all sections collapsed to headers during the drag.
- [ ] Reorder by changing each section's order number.
- [ ] Scroll automatically when the cursor nears the top or bottom edge.
- [ ] On drop, restore each section's previous collapsed state and save the order.
- [ ] Check in game which sections Forever players actually see.
- [ ] Confirm in game that the order is kept after a restart, and that cancelling a drag changes nothing.

---

## Results

Pending results.
