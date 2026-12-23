# Establish test frameworks

## Description

Run two checks with GitHub Actions on every pull request:

- Luacheck catches typos, undefined globals and unused code.
- busted runs unit tests on the addon's own logic, such as sorting, progress percentages, header grouping and saved order.

Neither runs the real game, so scrolling, dragging and quest item buttons still need testing in game.

## References

- [Luacheck](https://github.com/lunarmodules/luacheck)
- [busted](https://github.com/lunarmodules/busted)

## Substeps

- [ ] Run Luacheck on every pull request.
- [ ] Run busted on every pull request.
- [ ] Confirm that a deliberate mistake makes each check fail.

---

## Results

Pending results.
