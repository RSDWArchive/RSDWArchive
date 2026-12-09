# Updating Archive Data

New archive folders are generated locally with:

```powershell
python .\tools\UpdateArchiveData.py <arguments>
```

The pipeline detects the installed game root, reads the full UE4SS
`ProjectVersion`, uses the shared `E:\Github\Retoc\RSDragonwilds\<version>`
cache, runs the RSDWArchive CUE4Parse extractor against `E:\Github\CUE4Parse`,
writes `<version>\json`, `<version>\textures`, and `<version>\usmap`, updates
`website\data.config.json`, runs the website compile/index stage, generates
best-effort reports comparing the previous dataset to the new full version,
moves the previous dataset folder to `E:\Github` when reports complete, writes a
local Git commit batch plan, and writes `<version>\PipelineRun.json`.

Use the full detected game version as the dataset folder, for example
`0.11.2.2`.

## Prerequisites

- Install [git](https://git-scm.com/install/windows)
- Install [python 3](https://www.python.org/downloads/windows/)
- Install [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
- Git clone [CUE4Parse](https://github.com/FabianFG/CUE4Parse)
- Install [UE4SS](https://github.com/MichaelRyan2319/RSDragonwilds-UE4SS)
  - Enable it by editing `RSDragonwilds/Binaries/Win64/ue4ss/UE4SS-settings.ini`:
    ```
    ConsoleEnabled = 1
    GuiConsoleEnabled = 1
    ```
  - Enable keybinds in `RSDragonwilds/Binaries/Win64/ue4ss/Mods/mods.txt`:
    ```
    Keybinds : 1
    ```
  - Confirm dump works:
    - Launch the game and press the default keybind (`Ctrl + Numpad 9`, configurable in `RSDragonwilds/Binaries/Win64/ue4ss/Mods/Keybinds/Scripts/main.lua`) to open the console
    - Select the `Dumpers` tab
    - Click `Generate UHT Compatible Headers` (saved in `RSDragonwilds/Binaries/Win64/ue4ss/UHTHeaderDump`)
    - Click `Generate .usmap file` (saved in `RSDragonwilds/Binaries/Win64/ue4ss/RSDragonwilds-BUILD_INFO.usmap`)
- Install [retoc](https://github.com/trumank/retoc/releases) so that `retoc.exe` is in your PATH

## Example command

The defaults are set up for use on the original author's machine, but are fully configurable. An example run could look like this:

```powershell
python tools\UpdateArchiveData.py ^
  --game-root "C:\Program Files (x86)\Steam\steamapps\common\RSDragonwilds\RSDragonwilds" ^
  --retoc-base "C:\Tools\retoc\RSDragonwilds" ^
  --cue4parse-root "C:\Tools\CUE4Parse" ^
  --extract-mode json-only ^
  --resource-profile max --extract-workers max --skip-website ^
  --dry-run
```

After confirming the dry run works as intended, remove `--dry-run` from the command and run for real.

## Full Pipeline

Run the update without automatic Git commits:

```powershell
python .\tools\UpdateArchiveData.py --reports-mode best-effort --resource-profile max --extract-workers max
```

Run the update, create Git-safe commit batches, and push each batch:

```powershell
python .\tools\UpdateArchiveData.py --reports-mode best-effort --resource-profile max --extract-workers max --git-commit-batches --git-push-each
```

## Useful Checks

Preview what the pipeline will do:

```powershell
python .\tools\UpdateArchiveData.py --dry-run
```

Run a small extractor smoke test without compiling the website:

```powershell
python .\tools\UpdateArchiveData.py --skip-retoc --extract-limit 50 --skip-website --skip-config-update --reports-mode skip --extract-workers auto
```

Run a resume pass that fills missing outputs without rewriting current files:

```powershell
python .\tools\UpdateArchiveData.py --skip-retoc --extract-mode missing-only --reports-mode best-effort --resource-profile max --extract-workers max
```

Run only JSON or only texture extraction for investigation:

```powershell
python .\tools\UpdateArchiveData.py --skip-retoc --extract-mode json-only --extract-workers max --skip-website --skip-config-update --reports-mode skip
python .\tools\UpdateArchiveData.py --skip-retoc --extract-mode textures-only --extract-workers max --skip-website --skip-config-update --reports-mode skip
```

## Reports And Archival

Run only the report stage for two explicit versions:

```powershell
python .\tools\UpdateArchiveData.py --run-reports --skip-retoc --skip-extract --skip-config-update --skip-website --previous-version 0.11.2 --version 0.11.2.2 --skip-archive-previous --reports-mode best-effort
```

Reports default to `--report-detail summary`, which avoids the old full
rename-detecting diff and changelog pass. Use the historical deep report only
when needed:

```powershell
python .\tools\UpdateArchiveData.py --run-reports --skip-retoc --skip-extract --skip-config-update --skip-website --previous-version 0.11.2 --version 0.11.2.2 --skip-archive-previous --reports-mode required --report-detail full --report-timeout-minutes 0
```

Keep the previous dataset inside the repo instead of moving it to `E:\Github`:

```powershell
python .\tools\UpdateArchiveData.py --skip-archive-previous
```

## Git Commit Planning

Plan safe commit batches:

```powershell
python .\tools\PlanGitCommits.py
```

Create commit batches after reviewing the plan:

```powershell
python .\tools\PlanGitCommits.py commit-batches --execute
```

Create and push each batch:

```powershell
python .\tools\PlanGitCommits.py commit-batches --execute --push-each
```

The commit-batch command is a dry run unless `--execute` is added. The pipeline
also writes `<version>\GitCommitPlan.json` at the end of full runs.
