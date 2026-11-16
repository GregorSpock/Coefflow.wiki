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
from engine.panel import Panel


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
| `INPUT_TYPES`, `OUTPUT_TYPES` | optional | What each port carries: `"table"` or `"model"`, one per port. Without them every port is a table. See [Port types](#port-types) |
| `ALWAYS_RUN` | optional | `True`, or a `function(settings)` returning True, if the module's results can't be kept from one run to the next: it writes a file, reads something that changes, or draws random numbers with no seed |
| `rename_field(settings, old, new)` | optional | For field names held some other way, e.g. inside a condition |
| `output_name(settings, name)` | optional | What an incoming field is called on the way out, or None if dropped |

Modules can import from `engine`, from core `modules`, and from their own pack with relative imports, e.g. `from .. import common`.

**A module never touches the window.** Its `run` takes tables and gives tables, its panel is described with `engine.panel.Panel`, and a chart is drawn through the painter it is handed. That is what lets every module run from the [[Command Line]] and be tested with no screen. Don't import `PySide6` or anything from `ui`.

## The panel

`on_click(node)` builds a `Panel` and returns it. The window shows whatever the panel holds, and looks again after every click and keystroke.

```python
def on_click(node):
    panel = Panel(node, "My Module")
    panel.add_button("Mean: On", toggle_mean)          # top row; toggle_mean(panel, button) runs on a click
    panel.add_text_field("Name", node.settings.get("name", ""), type_name, blocked="")
    panel.refresh = show                               # called after the workflow runs
    show(panel)
    return panel


def show(panel):
    node = panel.node
    panel.clear_options()
    panel.lines = ["A line of information"]
    if not node.last_inputs or node.last_inputs[0] is None:
        panel.message = "Run the workflow to load the fields"
        return
    for column in node.last_inputs[0].columns:
        chosen = node.settings.get("column") == column
        panel.add_option(column, [("Use", choose, chosen)])   # a row of small buttons beside a label
    panel.preview = node.last_outputs[0] if node.last_outputs else None
    panel.note = "Shown at the bottom of the panel"


def choose(panel, button):
    panel.node.settings["column"] = button.value        # an option button's value is its row's label
    show(panel)
```

| On a panel | Holds |
|---|---|
| `lines` | Lines of information under the top row |
| `add_button(label, action)` | A top-row button. Change `button.text` to relabel it |
| `add_option(label, [(text, action, selected), ...])` | A labelled row of toggle buttons, e.g. a field with Y and X |
| `add_text_field(label, text, on_change)` | A text box; `on_change(panel, text)` runs after every edit |
| `preview` | A table to show, or None |
| `chart` | A function to draw in place of the table, or None |
| `message` | Shown when there is neither |
| `note` | Shown at the bottom |
| `next_panel` | Set to another panel to show it instead |

For a module that gives fields roles and has a few switches, `engine/roles.py` describes the whole panel in a few lines: see `modules/count/module.py` for an example.

## Drawing a chart

Set `panel.chart` to a `function(painter, area)`. `area` is the rectangle to draw in and `painter` draws: the window, a saved PNG and the tests each hand it a painter of their own, so the same code draws all three.

```python
from engine import chart


def show(panel):
    ...
    def draw(painter, area):
        chart.draw_scatter(painter, area, panel.table_font, xs, ys, "x label", "y label")
    panel.chart = draw
```

`engine/chart.py` has ready-made `draw_scatter`, `draw_lines`, `draw_bars` and `draw_correlogram`, and the pieces to build your own (`plot_rect`, `draw_axes`, `draw_labels`, `draw_key`). Ask for colours with `chart.colour("point")` rather than fixing them, so the chart follows the theme and the user's chart settings. The painter's own methods are:

| Method | Draws |
|---|---|
| `painter.line(colour, start, end, width=1)` | A line |
| `painter.lines(colour, points, width=1)` | A line through each point in turn |
| `painter.rect(colour, rect, width=0, radius=0)` | A rectangle; a width of 0 fills it |
| `painter.circle(colour, centre, radius, width=0)` | A circle |
| `painter.polygon(colour, points, width=0)` | A polygon |
| `painter.text(font, text, colour, rotated=False, midtop=(x, y))` | Text, placed by one point of its box: `topleft`, `midtop`, `midright`, `center`... |
| `painter.set_clip(rect)` | Only draws inside `rect` until `set_clip(None)` |

Every chart gets **Settings** and **Export PNG** buttons from the app, with nothing to add.

## Port types

A port carries a `"table"` or a `"model"`: the coefficient table of a fitted model with the details of its fit. A model output can go into any input, but an input that asks for a model won't take a plain table.

```python
OUTPUT_TYPES = ["model", "table"]              # Out 1 is the model, Out 2 the fitted data
INPUT_TYPES = [("model", "table"), "table"]    # In 1 is drawn as a model but takes a table too
```

To make a regression's Out 1 a model, record its fit with `engine.fits.record(...)` (see `modules/ols/module.py`), which is also what lets [[Forecast]], [[Wald Test]], [[Bootstrap]] and [Reg Table](Tables#reg-table) use it.

## Asking for a file

`engine.dialogs` has `choose_file()`, `choose_folder()`, `choose_xlsx_path()`, `choose_tex_path()` and `choose_png_path()`. Each returns `""` if the user cancels, and always when there is no window.

## Packs written for v0.2 or earlier

A pack that imports from `ui.panel`, `ui.fields`, `ui.clusters`, `ui.panel_models` or `ui.chart` still loads: those names now pass through to `engine`. New code should import from `engine` (`engine.panel`, `engine.field_panel`, `engine.cluster_panel`, `engine.model_panel`, `engine.chart`).

A pack that **drew its own chart with pygame** needs that code moved to the painter above: `pygame.draw.line(screen, colour, a, b, 2)` becomes `painter.line(colour, a, b, 2)`, and text drawn with `font.render` and `screen.blit` becomes `painter.text(font, text, colour, midtop=(x, y))`.

## Testing your module

Because modules don't need the window, one can be tried in a few lines of Python from the Coefflow folder:

```python
import pandas as pd
from engine import addons
from engine.node import Node

addons.load_all()
node = Node("My Module", 0, 0, 1)
node.settings = {"column": "gdp_growth"}
outputs = node.module.run([pd.read_csv("modules/input_data/sample_data.csv")], node.settings)
panel = node.on_click()          # the panel opens with no window
```

Coefflow's own tests are in `tests/`; run them with `python -m pytest tests`.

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
- That holds as long as the pack **only plugs in** through the add-on interface (`pack.py`, `module.py` and calls into Coefflow's code such as `engine`) and **doesn't contain or change Coefflow's own code**.
- If your pack needs a change to Coefflow itself, such as a new hook in `engine/`, that change is a modification of Coefflow and falls under the AGPLv3.

Read the exception for the exact terms; this summary isn't legal advice.

## Sharing your pack

- Share it as a `.zip` of the pack folder. Users unzip it and load it with **Add pack...**.
- To have it considered for the main project, open an issue on the [Issues](https://github.com/GregorSpock/Coefflow/issues) tab, attach the `.zip` and describe what it adds. Submitted packs are reviewed before they're added. By submitting a pack for the main project, you agree to license it under the AGPLv3 with the add-on exception.

## Documenting your pack

Write a page for it with [[Module Page Template]], and add it to [[Add-ons]], [[Home]] and the sidebar.
