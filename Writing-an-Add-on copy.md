# Writing an Add-on

A pack is a folder you can share. Load it with **Settings > Add-ons > Add pack...** (see [[Add-ons]]).

## Folder layout

```
my_pack/
├── pack.py            required: name, description and toolbar tabs
├── version.txt        optional: version number on the first line, e.g. 1.0.0
├── descriptions.txt   optional: the ? help text for each module
├── common.py          optional: code shared by the pack's modules
├── sample_data/       optional: tables to try the modules on
└── my_module/         one folder per module
    └── module.py
```

The folder is copied into `addons/` under a name made importable: `My Pack-2` becomes `my_pack_2`.

## pack.py

```python
NAME = "My Pack"                       # shown in Settings > Add-ons
DESCRIPTION = "One line on what the pack adds"
TABS = {
    "Describe": ["My Module"],         # toolbar tab -> module names, as shown on the toolbar
}
```

A tab that already exists gets the modules added to its end; a new tab name makes a new tab.

`pack.py` is loaded when the app starts, so keep it to these settings. The modules themselves are imported only when they're needed, and checked when the pack is added, so a slow import (a big library, say) doesn't hold up the start.

## Module folder names

A module's folder is its toolbar name in lower case with spaces, `-`, `.` and `/` turned into `_`: **My Module** lives in `my_module/`, **Chi-Square** in `chi_square/`. A module whose name matches a core module is never loaded from a pack.

## module.py

```python
from ui.panel import Panel


INPUTS = 1
OUTPUTS = 1
INPUT_SPECS = [
    ("Data", "any table"),
]
OUTPUT_SPECS = [
    ("Result", "what the output holds"),
]
FIELD_SETTINGS = ["column"]            # settings that hold field names, kept in step with renames upstream


# Opens the module's panel when it is clicked
def on_click(node):
    panel = Panel(node, "My Module")
    ...
    return panel


# Takes a list of input tables and the node's settings dict; returns a list of output tables
def run(inputs, settings):
    data = inputs[0]
    ...
    return [result]
```

| Name | Required | Meaning |
|---|---|---|
| `INPUTS`, `OUTPUTS` | yes | Number of input and output ports |
| `INPUT_SPECS`, `OUTPUT_SPECS` | recommended | `(name, description)` per port, shown in the panel |
| `run(inputs, settings)` | yes | Returns one pandas DataFrame per output. Raise `ValueError` with a plain message to show the user what to fix |
| `on_click(node)` | yes | Returns a `Panel`, or None |
| `FIELD_SETTINGS` | if settings hold field names | Each can hold one name, a list, or a dict keyed by name |
| `GROWING_INPUTS = True` | optional | A new empty input appears each time one is connected ([Reg Table](Tables#reg-table)) |
| `REQUIRED_INPUTS` | optional | Leaves later inputs optional |
| `rename_field(settings, old, new)` | optional | For field names held some other way, e.g. inside a condition |
| `output_name(settings, name)` | optional | What an incoming field is called on the way out, or None if dropped |

Modules can import from the app (`engine`, `ui`, core `modules`) and from their own pack with relative imports, e.g. `from .. import common`.

## descriptions.txt

```
# Lines starting with # are notes and aren't shown.

[My Module]
First paragraph of help.

A blank line starts a new paragraph.
```

The name in brackets must match the toolbar name. The file is re-read each time help is opened, so edits show without restarting.

## Licensing your pack

Coefflow is licensed under the AGPLv3 with an **[add-on exception](https://github.com/GregorSpock/Coefflow/blob/main/ADDON-EXCEPTION.md)**. In short:

- **Your pack is yours.** You can license it however you like, keep it private or sell it, even though it runs inside Coefflow and imports its code.
- That holds as long as the pack **only plugs in** through the add-on interface (`pack.py`, `module.py` and calls into Coefflow's code such as `engine` and `ui`) and **doesn't contain or change Coefflow's own code**.
- If your pack needs a change to Coefflow itself, such as a new hook in `engine/`, that change is a modification of Coefflow and falls under the AGPLv3.

Read the exception for the exact terms; this summary isn't legal advice.

## Sharing your pack

- Share it as a `.zip` of the pack folder. Users unzip it and load it with **Add pack...**.
- To have it considered for the main project, open an issue on the [Issues](https://github.com/GregorSpock/Coefflow/issues) tab, attach the `.zip` and describe what it adds. Submitted packs are reviewed before they're added. By submitting a pack for the main project, you agree to license it under the AGPLv3 with the add-on exception.

## Documenting your pack

Write a page for it with [[Module Page Template]], and add it to [[Add-ons]], [[Home]] and the sidebar.
