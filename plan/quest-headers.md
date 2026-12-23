# Add Quest Headers

## Description

Group quests under collapsible Quest Headers inside the Quests section, with sorting and a current zone filter. This completes the MVP.

**Header types.** Every header type in the main quest log appears in the tracker too, including zones, classes, professions and dungeons.

**Header style, first version.** Match the quest log headers below, with a dark brown bar, a thin border, muted text on the left and a gold plus or minus on the right. Start from Blizzard's own template, `ListHeaderVisualTemplate`, and narrow it from the quest log's 289 to fit the tracker's 260 width. Expect to adjust the look after seeing it in game.

![Collapsed headers in the quest log](images/quest-log-headers.png)

**Sorting.** The modes are Alphabetical, Level and Progress, applied within each header. The game doesn't give a quest's progress as a percentage, but it reports how much of each objective is done and required, and progress bar objectives have their own percentage. The proposal is to average a quest's objectives, so 5 of 10 kills plus one finished objective is 75%.

**Current zone filter.** The button hides quests from other zones and updates as you travel. Class, profession and dungeon quests stay visible, so the addon must reliably tell zone headers from the other types.

**Independent from the quest log.** Collapsing, sorting or filtering in the tracker doesn't change the quest log, and the reverse is also true.

## References

- [QuestLogDocumentation.lua](https://github.com/Gethe/wow-ui-source/blob/forever/Interface/AddOns/Blizzard_APIDocumentationGenerated/QuestLogDocumentation.lua): quest, header and objective data available to addons.
- [Blizzard_QuestObjectiveTracker.lua](https://github.com/Gethe/wow-ui-source/blob/forever/Interface/AddOns/Blizzard_ObjectiveTracker/Blizzard_QuestObjectiveTracker.lua): how the Quests section picks and orders its quests.
- [QuestMapFrame.xml](https://github.com/Gethe/wow-ui-source/blob/forever/Interface/AddOns/Blizzard_UIPanels_Game/Mainline/QuestMapFrame.xml): the quest log's header template.

## Substeps

- [ ] Add collapsible Quest Headers for every header type in the quest log.
- [ ] Style the headers like the quest log, then adjust the look after seeing it in game.
- [ ] Add a sort button with Alphabetical, Level and Progress modes, applied within each header.
- [ ] Add a current zone button that hides quests from other zones and updates as you travel.
- [ ] Keep class, profession and dungeon quests visible when the current zone button is on.
- [ ] Remember collapsed headers, sort mode and the zone filter between sessions.
- [ ] Confirm in game that headers, sorting and the zone filter work together with scrolling, and survive a full game restart.

---

## Results

Pending results.
