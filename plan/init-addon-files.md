# Init repo with addon files

## Description

Add the minimum files World of Warcraft needs to list and load the addon. They go in a folder named `Objscroller`:

- `Objscroller.toc` holds the metadata and lists the files to load. Its name must match the folder.
- `Objscroller.lua` holds the code.

Starting contents of `Objscroller.toc`:

```
## Interface: 16001
## Title: Objscroller
## Notes: Scrolling for the objective tracker
## Author: TBD
## Version: 0.1.0
## SavedVariables: ObjscrollerDB

Objscroller.lua
```

`16001` is the interface number for Forever 1.60.x. `SavedVariables` is only needed once the addon saves settings.

## References

- [Forever addon kit](https://github.com/Thunderz96/forever-addon-kit): community findings on addon development for Forever, including the interface number.

## Substeps

- [ ] Choose the author name to show in the `.toc`.
- [ ] Add `Objscroller.toc`.
- [ ] Add `Objscroller.lua`.
- [ ] Confirm in game that Objscroller appears in the addon list and loads without errors.

---

## Results

Pending results.
