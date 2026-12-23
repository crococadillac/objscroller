# Show more than 25 quests (optional)

## Description

The quest log holds 40 quests, but the game stops tracking at 25, even when an addon asks for more. This was confirmed in game on December 23, 2026.

Explore whether Objscroller could keep its own list of extra quests and show them in the Quests section. The game wouldn't treat those quests as tracked.

## References

- [QuestConstantsDocumentation.lua](https://github.com/Gethe/wow-ui-source/blob/forever/Interface/AddOns/Blizzard_APIDocumentationGenerated/QuestConstantsDocumentation.lua): the limits of 25 tracked quests and 40 quests in the log.

## Substeps

- [ ] Explore showing extra quests in the Quests section, up to the quest log's limit of 40.
- [ ] Check what those extra quests lose, such as map markers.
- [ ] Decide whether it works well enough to build.

---

## Results

Pending results.
