# Writing an Add-on

A pack is a folder you can share. Load it with **Settings > Add-ons > Add** (see [[Add-ons]]).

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

## Documenting your pack

Add a page to this wiki by copying [[Module Page Template]], and add it to [[Add-ons]], [[Home]] and the sidebar.
