# Reporting Bugs

Found something that doesn't work? Report it on the project's **[Issues](https://github.com/GregorSpock/Coefflow/issues)** tab. A good report gets fixed much faster, and this page shows what to include.

You need a free GitHub account to open an issue.

## Is it a bug?

| It's a bug if... | It's probably not if... |
|---|---|
| The app crashes or freezes | A module is red because a setting isn't chosen yet: click it and read **Last run error** first |
| A module gives a wrong or impossible result | A model drops rows because some fields have missing values: check N |
| A button or setting does nothing, or the wrong thing | The feature doesn't exist yet: that's a **feature request** (see below) |
| The wiki or **?** help says one thing and the app does another | The [known issues](#known-issues) below already describe it |
| Coefflow.exe or the installer fails to set things up | |

Not sure? Report it anyway, and say you're not sure.

## Before you report

1. **Search the existing issues.** Type a few words into the search box on the [Issues](https://github.com/GregorSpock/Coefflow/issues) tab, and clear the `is:open` filter to include closed ones. If someone has already reported it, add a comment with anything new, or a 👍 reaction, instead of opening a new issue.
2. **Check you're up to date.** The bug may already be fixed. On Windows, run `CoefflowInstaller.exe` to update; otherwise see [[Installing Coefflow]].
3. **Try to make it happen again.** A bug you can repeat step by step is one that can be fixed.

## Find the error message

Coefflow tells you what went wrong in two places:

- **On the module:** click the red module. Its panel shows **Last run error** with the message.
- **In a terminal:** run Coefflow with `python main.py` from its folder. Every failed module prints a line like `OLS (#3): Choose a dependent variable`, and a crash prints a *traceback*: a block of lines ending in an error. Copy **all** of it.

`Coefflow.exe` and the Start menu shortcut open the app without a terminal, so you won't see these messages. To get them, open a terminal in the Coefflow folder, run `python main.py`, and make the bug happen again.

## Open the issue

1. Go to the **[Issues](https://github.com/GregorSpock/Coefflow/issues)** tab and click **New issue**.
2. Give it a short, specific **title**:
   - Good: *Forecast crashes when the new data has a text field the model never saw*
   - Not so good: *Forecast broken*
3. Paste the template below into the description and fill it in.
4. Drag in any files or screenshots (see [Attachments](#attachments)).
5. Click **Submit new issue**.

### Bug report template

````markdown
**What happened**
A clear description of the bug.

**What I expected to happen**


**Steps to reproduce**
1. Drag Input Data and OLS onto the canvas and connect them
2. Set Y = unemployment, X = gdp_growth
3. Click Run
4. ...

**Error message**
```
Paste the Last run error and/or the full terminal output here
```

**Module(s) involved**
e.g. OLS, Forecast. For add-on modules, give the pack and its version too (Settings > Add-ons), e.g. Causal 0.1.0

**My setup**
- Coefflow version: (bottom left of the start screen, or run `python main.py --version`)
- How I start it: (Coefflow.exe / Start menu / python main.py)
- Operating system: (e.g. Windows 11, macOS 14, Ubuntu 24.04)
- Python version: (run `python --version`)
- Theme: (Retro, Dark or Light)

**Anything else**
Screenshots, a workflow file, a small example of the data...
````

## Finding your setup details

| Detail | Where to find it |
|---|---|
| Coefflow version | The bottom-left corner of the start screen, or `python main.py --version`. If you installed with `CoefflowInstaller.exe` or git, `git log -1 --oneline` in the Coefflow folder pins it down exactly |
| Add-on pack versions | **Settings > Add-ons**: the version is under each pack's name |
| Python version | Run `python --version` in a terminal |
| Package versions | For bugs in a model's numbers, run `pip show pandas statsmodels scipy PySide6` and paste the `Name` and `Version` lines |

## Attachments

Drag files straight into the issue's text box to attach them.

- **Screenshots** help most for drawing, layout or panel bugs. Include the whole window if you can.
- **The workflow file** (`.confw`, from **File > Save**) lets the bug be reproduced exactly. GitHub only accepts some file types, so put it in a `.zip` first.
- **A small example of the data**: the fewest rows and columns that still show the bug. If it happens with the built-in sample data or a [sample workflow](Sample-Workflows), say which: then no data is needed at all.

### Keep private things private

Issues are **public**: anyone can read them, and they can't be fully deleted.

- **Don't attach confidential or personal data.** Make a small made-up table that shows the same problem, or use the sample data.
- A workflow file holds your module **settings**, not your data, but those include **file and folder paths**, which can show your username or folder names. Open the file in a text editor and check before attaching it.
- Terminal output can include paths too. Edit them out if you need to: replace them with something like `C:\Users\me\...`.

## Feature requests and questions

Open an issue for these too, but say what it is in the title:

- **Feature requests:** start the title with *Feature:* and describe what you want to do and why, not only how. For example: *Feature: let Filter keep rows by a condition typed in its panel*.
- **New modules or add-on packs:** if you've built one, see [[Writing an Add-on]] and attach the pack folder as a `.zip`. Submitted packs are reviewed before they're added to the main project.
- **Questions on how to do something:** check [[Building Your First Workflow]], the [[Sample Workflows]] and the module's page first, then ask away.

## After you report

- You'll get a GitHub notification when someone replies. Check back if you're asked for more detail. A report that can't be reproduced may be closed until more information arrives.
- Labels show where it stands, e.g. `bug`, `confirmed`, `needs info` or `fixed in next release`.
- When it's fixed, the issue is closed with a link to the change, and the fix arrives with your next update.

## Known issues

These are already known, so you don't need to report them:

| Module | Issue | Workaround |
|---|---|---|
| [[Filter]] | No box to type a row condition yet | Use [[Split]] with **Rows to Out 1: Condition** and take Out 1 |
| [[Bootstrap]] | **Stop** doesn't interrupt it part way through its draws | Use fewer draws while trying things out |
| [[Database]] | A field or table named after a blocked word, such as `update`, is refused | Write the name in quotes: `"update"` |

## See also

[[Home]] · [[Installing Coefflow]] · [[Building Your First Workflow]] · [[Core Modules]] · [[Add-ons]]
