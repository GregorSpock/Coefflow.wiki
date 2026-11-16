# Module Page Template

Copy this when documenting a new add-on pack. Use **one page per pack**, named after the pack (e.g. `Causal.md`), with one `##` section per module. (Core modules have a page each, with the same headings one level up.) Keep the headings in this order so every page reads the same way, and drop any section that doesn't apply.

Section anchors come from the heading: `## Brant Test` is linked as `Ordered#brant-test`.

The facts for each section are in the pack's code:

| Section | Where to find it |
|---|---|
| Version, tab | `pack.py`, `version.txt` |
| Summary | `descriptions.txt` (first paragraph) |
| Ports | `INPUT_SPECS`, `OUTPUT_SPECS` in `module.py`, and `INPUT_TYPES`, `OUTPUT_TYPES` for which are model ports |
| Settings | `on_click` and the `settings.get(...)` defaults in `module.py` |

---

````markdown
# <Pack name>

**Pack:** <NAME> · **Version:** <version.txt> · **Toolbar tab:** <tab(s)>

<One or two sentences on what the pack is for.>

| Module | Use it to |
|---|---|
| [<Module>](#<module-anchor>) | <one line> |

---

## <Module>

<One-paragraph summary: what it does and when to use it. Match the ? help text.>

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | <name> | <what the table must hold> |
| Out 1 | <name> | <columns and rows> |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one), **X** (any), **C** (any) | none |
| <button / Set box key> | <choices> | <default> |

### How it works

<Optional: the method in a few steps or one formula.>

### Reading the results

<What each statistic means and the rule of thumb for acting on it. A table works well for tests.>

### Example

<Which sample data columns to use, and a small diagram:>

```
Input Data ──► <Module> ──Out 1──► Output Data
```

### Notes

- <Assumptions, limits, common mistakes, related modules.>
````
