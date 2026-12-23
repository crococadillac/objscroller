# Make the tracker scroll

## Description

> [!IMPORTANT]
> **Test quest item buttons first.** Changing Blizzard's frames can make the game block protected actions, and the tracker's item buttons are the likeliest to break. Test this in game before building the rest. If it fails, we may need our own item buttons.

Each section of the tracker, such as Quests or Profession, scrolls on its own when it has more items than fit. In this image, Quests (red) and Profession (blue) scroll independently:

![Objective tracker with the Quests items marked in red and the Profession items marked in blue](images/tracker-independent-scrolling.png)

**Containers.** Each section's items go in their own scrolling container, at the tracker's existing width. The section's header stays outside the container, so it is always visible. Name our frames with an `Objscroller` prefix, such as `ObjscrollerContainer`, because Blizzard already uses `ObjectiveTrackerContainer` as a prefix for its own code.

**Height.** The tracker doesn't draw everything and hide the overflow. It stops adding quests when it runs out of height. We have to give it more height to fill, then show a window onto the result.

**Headers at the minimum height.** Blizzard's height check ignores the gaps between sections, so all 11 headers can pass it and still run 13 past a 400-high frame. The check also hides a collapsed header when that section's first item wouldn't fit, along with the sections checked after it. Objscroller has to keep those headers visible. This is unlikely to come up in Forever, but it matters for retail. The 400 minimum applies only when the tracker has been moved in Edit Mode. In its default position, the height comes from the screen.

![Mock-up of Blizzard's current tracker at 400 high with all 11 sections collapsed](images/tracker-11-sections-collapsed.png)

*Mock-up drawn from Blizzard's layout code, not a screenshot. Some section names in the game may differ.*

## References

- The parent frame is `ObjectiveTrackerFrame`, and its header is `ObjectiveTrackerFrame.Header`.
- [Blizzard_ObjectiveTrackerModule.lua](https://github.com/Gethe/wow-ui-source/blob/forever/Interface/AddOns/Blizzard_ObjectiveTracker/Blizzard_ObjectiveTrackerModule.lua): how a section lays out its items, and where it stops when it runs out of height.
- [Blizzard_ObjectiveTrackerContainer.lua](https://github.com/Gethe/wow-ui-source/blob/forever/Interface/AddOns/Blizzard_ObjectiveTracker/Blizzard_ObjectiveTrackerContainer.lua): how the tracker stacks its sections and shares out height.
- [Blizzard_ObjectiveTrackerManager.lua](https://github.com/Gethe/wow-ui-source/blob/forever/Interface/AddOns/Blizzard_ObjectiveTracker/Blizzard_ObjectiveTrackerManager.lua): the list of sections. Read this list rather than matching names, because `ProfessionsRecipeTracker` doesn't follow the `.*ObjectiveTracker` pattern.

The 11 sections, in Blizzard's default order:

1. `ScenarioObjectiveTracker`
2. `UIWidgetObjectiveTracker`
3. `CampaignQuestObjectiveTracker`
4. `QuestObjectiveTracker`
5. `AdventureObjectiveTracker`
6. `AchievementObjectiveTracker`
7. `MonthlyActivitiesObjectiveTracker`
8. `InitiativeTasksObjectiveTracker`
9. `ProfessionsRecipeTracker`
10. `BonusObjectiveTracker`
11. `WorldQuestObjectiveTracker`

## Substeps

- [ ] Test in game that quest item buttons still work, in and out of combat, after changing Blizzard's frames.
- [ ] Put each section's items in their own scrolling container, with the header outside it.
- [ ] Scroll the section under the cursor with the mouse wheel.
- [ ] Update the scroll range when quests are added, finished or collapsed.
- [ ] Share the height so that short sections show in full and longer ones split the space that is left.
- [ ] Find a good way to keep every section header visible and inside the frame at the minimum height.
- [ ] Keep Edit Mode position, height and text size working.
- [ ] Confirm in game, with more items than fit in two sections, that each one scrolls to its end, every section header stays visible, and quest item buttons still work in and out of combat.

---

## Results

Pending results.
