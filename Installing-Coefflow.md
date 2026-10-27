# Installing Coefflow

Coefflow runs on Windows, macOS and Linux. It needs **Python 3.10 to 3.13** (pygame, which draws the app, has no packages for newer versions yet).

| You're on... | Easiest way |
|---|---|
| Windows, and want updates | [CoefflowInstaller.exe](#windows-installer-recommended) |
| Windows, with a downloaded copy | [Coefflow.exe](#windows-coefflowexe) |
| macOS or Linux, or you prefer the terminal | [Run from source](#run-from-source-any-system) |

---

## Windows: installer (recommended)

**`CoefflowInstaller.exe`** downloads Coefflow from GitHub and keeps it up to date.

1. Download `CoefflowInstaller.exe` from the [repository](https://github.com/GregorSpock/Coefflow) and run it.
2. It needs **git** to download Coefflow. If you don't have it, the installer offers to install it for you.
3. Choose a folder to install into. Coefflow is downloaded there and added to the **Start menu**.
4. On first set-up it offers a **desktop shortcut** and help pinning Coefflow to the taskbar.
5. It then offers to start Coefflow.

**To update**, run `CoefflowInstaller.exe` again (it's also in the Coefflow folder). It checks GitHub, lists what's new and updates your copy. Updates never overwrite your settings, workflows, outputs or the add-on packs you've added yourself. The packs that come with Coefflow are updated with it. If you've edited Coefflow's own files, it stops and explains rather than overwrite your changes.

**Downloaded a ZIP instead?** Run the installer from inside that folder and it offers to turn the copy into one that can be updated.

## Windows: Coefflow.exe

In a copy of Coefflow (from the installer, a clone or **Code > Download ZIP**), double-click **`Coefflow.exe`**. It:

1. Finds a suitable Python. If there's none, it offers to install Python 3.13 for you.
2. Installs the Python packages Coefflow uses the first time, and again whenever an update changes them. A window shows the download progress.
3. Starts Coefflow.

After the first run, Coefflow is in the **Start menu**, so you can find it by searching from the taskbar.

Keep `Coefflow.exe` in the same folder as `main.py`. If you move the folder, run it once from the new place and the Start menu entry is updated.

## Run from source (any system)

1. Install [Python](https://www.python.org/downloads/) 3.10 to 3.13.
2. Download Coefflow, with **Code > Download ZIP** on the [repository](https://github.com/GregorSpock/Coefflow) page, or with git:

   ```bash
   git clone https://github.com/GregorSpock/Coefflow.git
   cd Coefflow
   ```

3. Install the packages it uses:

   ```bash
   pip install -r requirements.txt
   ```

4. Start it:

   ```bash
   python main.py
   ```

On Linux you may also need Tk for the file dialogs, e.g. `sudo apt install python3-tk`.

To update a git copy, run `git pull` in the folder, then `pip install -r requirements.txt` again in case the packages changed.

## First start

The start screen has a **Start** and an **Exit** button, a **Load all modules** switch and a theme button.

- **Load all modules: On** loads every module before the app opens, so nothing pauses the first time you use it. If one fails to load, a message lists it.
- The theme button switches between **Normal**, **Retro** and **Y2K**. You can change it later in **Settings > Theme**.

Then follow [[Building Your First Workflow]], or open one of the [[Sample Workflows]].

## Uninstalling

1. Run `Coefflow.exe --unregister` to remove the Start menu entry and desktop shortcut (Windows only).
2. Delete the Coefflow folder. Save anything you want to keep from it first, such as your workflows and outputs.

## Upgrading from Coefflow's predecessor

Workflows saved under the legacy name (`.ectyx` files) still open and save as before. To give one the new `.confw` extension, use **File > Save As**. The installer also finds an older Coefflow copy and replaces its old Start menu shortcuts.

## Problems?

| Problem | Try |
|---|---|
| *Windows protected your PC* when opening `Coefflow.exe` or the installer | The files aren't code-signed, so Windows doesn't recognise them yet. Click **More info**, then **Run anyway** |
| *No suitable Python* | Install Python 3.10 to 3.13 from python.org, ticking **Add python.exe to PATH**, then run Coefflow again |
| pygame fails to install | Your Python is too new. Install Python 3.13 alongside it |
| The file dialogs don't open (Linux) | Install Tk: `sudo apt install python3-tk` |
| Something else | See [[Reporting Bugs]] |
