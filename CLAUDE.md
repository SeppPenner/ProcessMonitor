# Project rules for Claude

## What this is

ProcessMonitor is a small Windows Forms desktop application. The user picks a running process from
a combo box, the program then samples that process's private working set and its processor time and
draws both as a line chart over the time. Optionally every sample is appended to two CSV files, and
each of the two charts can be saved as an image. The UI is bilingual (German, English) and
switchable at runtime through a second combo box. Distribution happens as an Inno Setup installer,
not as a NuGet package.

One solution `src/ProcessMonitor.sln` with exactly one project,
`src/ProcessMonitor/ProcessMonitor.csproj`. There is no test project, no example project and no
second project of any kind.

Layout inside `src/ProcessMonitor`:

- `Program.cs`: entry point, `[STAThread]`, `Application.Run(new Main())`.
- `Main.cs`: the whole application logic. Process enumeration, the two performance counters, the
  background worker that samples them, CSV logging, the image export and the language handling.
- `Main.Designer.cs` plus `Main.resx`: Windows Forms designer output. `Main.resx` is about 524 kB
  because the window icon is embedded in it. Designer code is generated, it does not follow the hand
  written conventions below, do not reformat it by hand.
- `ComboboxItem.cs`: one entry of the process combo box, `Text` (`name | id`) plus `Value` (the
  process identifier as `object`), `ToString` returns `Text` so the combo box shows it.
- `UiThreadInvoke/UiThreadInvokeClass.cs`: the extension method `UiThreadInvoke(this Control, Action)`
  that marshals a delegate onto the UI thread. Everything the background worker touches on the form
  goes through it.
- `GlobalUsings.cs`: all usings of the project.
- `languages/de-DE.xml` and `languages/en-US.xml`: the UI texts.
- `ProcessMonitor.ico`: application and installer icon, about 345 kB. `License.txt`: shipped next to
  the executable.

Four NuGet packages, all referenced directly in the project file:

- `GitVersion.MsBuild`, versioning out of the git tags.
- `HaemmerElectronics.SeppPenner.Language`, the translation.
- `System.Windows.Forms.DataVisualization`, the chart control.
- `System.Data.SqlClient`, which no line of this project uses, see the quirks below. Removing it
  breaks both charts at runtime without any compiler complaint.

Translation comes from the package
[HaemmerElectronics.SeppPenner.Language](https://www.nuget.org/packages/HaemmerElectronics.SeppPenner.Language/)
(assembly and namespace `Languages`, source in the sibling repository `CSharpLanguageManager`). Its
runtime contract is convention based and this project depends on it:

- `LanguageManager` loads every `*.xml` from a `languages` directory beside the executing assembly.
- Each file deserializes into `Identifier`, `Name` and `Words/Word/Key` plus `Value`. The identifier
  must be a culture name that `CultureInfo` understands (`de-DE`, `en-US`).
- `GetWord` returns `null` for an unknown key, it does not throw and it does not fall back to
  another language. A new UI text therefore has to be added to **both** language files, otherwise
  one language silently shows an empty string.
- The two XML files are copied to the output directory with `CopyToOutputDirectory=Always`, the same
  holds for `License.txt`. Removing that is what makes the shipped program start without any texts.

## Build

```powershell
dotnet build src/ProcessMonitor.sln
```

- Single target framework `net11.0-windows`, `WinExe`, `UseWindowsForms`, `RuntimeIdentifiers`
  `win-x64`. This is a Windows only application, the performance counter API it uses exists nowhere
  else.
- All build properties live directly in `src/ProcessMonitor/ProcessMonitor.csproj`. There is no
  `Directory.Build.props` in this repository.
- `TreatWarningsAsErrors` is enabled, so every warning breaks the build, NuGet warnings (`NU****`)
  from restore included. A clean build reports zero warnings, keep it that way.
- `NU1803` (HTTP source usage during restore) is the one warning suppressed via `NoWarn`. Fix
  warnings instead of extending that list. `NuGetAudit` and `NuGetAuditMode=all` are on, so a
  vulnerable transitive package fails the build too.
- `EnforceCodeStyleInBuild` is **not** set, so the `IDE****` severities from `src/.editorconfig` are
  reported in the IDE only. That is the reason why the generated `Main.Designer.cs` with its block
  scoped namespace does not break the build although the editorconfig asks for file scoped ones.
- Versions come from GitVersion.MsBuild out of the git tags, for example `1.0.8-1` for the first
  commit after tag `1.0.7`. Never edit a version property or an assembly version by hand.
- Restore needs nuget.org. If a private feed is configured globally on the machine and answers 404
  for public packages, restore fails with `NU1301`. Then build with an explicit source:
  `dotnet build src/ProcessMonitor.sln --source https://api.nuget.org/v3/index.json`.
- `Setup/build-setup-files.bat` deletes all `bin` and `obj` folders below `src`, then runs
  `dotnet publish -c Release -r win-x64 --self-contained true -o bin/publish` and removes the `*.pdb`
  files from the publish output. The installer ships the whole runtime, so the target machine needs
  no .NET installation, at the price of roughly 120 MB of publish output. The batch file does **not**
  run the Inno Setup compiler, that is a separate manual step.
- **There are no tests in this repository.** Never claim a test run happened. Verification means a
  clean build, and where behaviour changed, starting the built executable, selecting a process and
  watching the two charts fill.

## Code conventions

Follow the surrounding code, it is consistent throughout the hand written files:

- File header comment block with `<copyright file="..." company="Hämmer Electronics">` and a
  `<summary>`, then the file-scoped namespace `ProcessMonitor` or `ProcessMonitor.UiThreadInvoke`.
- XML doc comments on every type and every member, private members and event handlers included, no
  exceptions.
- `Nullable`, `ImplicitUsings` and `LangVersion latest` are enabled.
- New `using` directives go into `src/ProcessMonitor/GlobalUsings.cs`, inside the existing
  `#pragma warning disable IDE0065` block, never at the top of a file. The editorconfig requires
  usings inside the namespace (`csharp_using_directive_placement=inside_namespace:warning`), which
  global usings cannot satisfy, that is what the pragma is for. Do not add other pragmas. The
  comment text in that block is German because Visual Studio generated it, leave it alone.
- Fields, properties, methods and events are always accessed with `this.` qualification
  (`dotnet_style_qualification_for_*` at severity `warning`).
- `src/.editorconfig` also enforces braces everywhere, no multiple blank lines, four spaces, CRLF,
  UTF-8, file scoped namespaces and `IDE0005` as warning. Analyzer warnings are fixed, not silenced.
- Event handler methods are named after the control and the event without an underscore
  (`ComboBoxProcessesSelectedIndexChanged`, `ButtonSaveCpuImageClick`, `TimerRefreshTick`). The
  designer wires them, so renaming one means editing `Main.Designer.cs` as well.
- Anything the background worker wants to read from or write to a control goes through
  `this.UiThreadInvoke(...)`, see `GetDelay`, `GetCurrentSelectedItem` and `AddPointXyToSeries`.
  Touching a control directly from `Refresh` is what breaks the program at runtime, not at compile
  time.

## Known quirks

Do not silently "clean up" these, they are existing behaviour:

- **The `System.Data.SqlClient` reference is not dead weight.** `ChartPicture.Paint` calls
  `ChartImage.DataBind` on every single render, no matter whether a data source is set, and that
  method pulls in `System.Data.SqlClient, Version=4.6.0.0`. The chart package does not ship it, so
  without the explicit reference both charts paint nothing but a red cross and every `SaveImage`
  call throws `FileNotFoundException`. The compiler cannot see any of this, an "unused reference"
  cleanup silently breaks the program.
- **`System.Windows.Forms.DataVisualization` cannot be updated.** `1.0.0-prerelease.20110.1` from
  2020 is the newest version that ever existed, the package never got a stable release. Because of
  that `dotnet list package --outdated` prints "not found in the sources" for it, it is not a broken
  reference. Only `dotnet list package --outdated --include-prerelease` gives the real answer, and
  there the package does not show up at all, which is the proof that it is up to date.
- **`Main.Refresh(object, DoWorkEventArgs)`** is an overload of the inherited `Control.Refresh()`,
  not an override and not a UI refresh. It is the `DoWork` handler of `backgroundWorkerRefresh` and
  runs on a background thread.
- **The startup order in `Initialize` is load bearing.** `InitializeLanguageManager` calls
  `SetCurrentLanguage("de-DE")` **before** it subscribes to `OnLanguageChanged`, so that call
  changes no caption and leaves `this.language` null. The field is assigned for the first time when
  the following `LoadLanguagesToCombo` sets `SelectedIndex = 0`, which raises the combo box event and
  goes through `SetCurrentLanguageFromName`. Directly after that `Initialize` returns early if
  `this.language` is still null, and that early return skips the background worker, both charts,
  both series and the timer. Swapping those two calls therefore does not produce an empty label, it
  produces a program that does nothing at all.
- **The timer interval is 10 ms.** `TimerRefreshTick` enumerates every process on the machine with
  `Process.GetProcesses()` a hundred times per second and syncs the combo box against the result.
  That is where the program's own CPU load comes from.
- **There is no start button.** Selecting an entry in the process combo box is what starts the
  measurement, in `ComboBoxProcessesSelectedIndexChanged`. The handler then disables the combo box
  and the CSV check box and enables "end measuring".
- **The delay is applied twice per pass with CSV logging and once without.** The CSV branch of
  `Refresh` sleeps after the RAM sample and again after the CPU sample, the branch without logging
  sleeps only after the RAM sample. Both branches add one point per counter per pass, so switching
  the check box changes the sampling rate.
- **The CSV file names use `hh` without a designator.** `Processlog_RAM_yyyyMMddhhmmss.csv` and the
  timestamp column `dd.MM.yyyy-hh:mm:ss` are 12 hour formats without AM/PM, so 13:05 and 01:05 look
  identical. The files land in a `log` directory next to the executing assembly, which is the
  installation directory, so a machine wide install needs write access there.
- **The window title is the fixed string `Process Monitor`** from the designer, not the product
  version. Unlike in the sibling repositories you cannot read the GitVersion version off the running
  program, check `FileVersionInfo` of the executable instead.
- **`ComboboxItem.Value` is typed `object`** and cast back with `(int)` at every use. It holds a
  process identifier and nothing else.
- **`.gitignore` excludes `*.exe` and `[Bb]in`**, and `Setup/ProcessMonitor-Setup.exe` is not tracked
  any more. Up to and including 1.0.8 it was added with `git add -f` for every release, now it hangs
  on the GitHub release of its version tag.
- **`Setup/ProcessMonitor-Setup.iss` is UTF-8 with BOM** and has to stay that way. Inno Setup 6 reads
  a script as UTF-8 only when the BOM is there, without it the file is interpreted in the system ANSI
  codepage and `Hämmer Electronics` becomes `HÃ¤mmer Electronics` in the installer. Editors that save
  "UTF-8 without BOM" by default silently break this.
- **`src/ProcessMonitor.sln.DotSettings`** is tracked and holds nothing but a ReSharper user
  dictionary (`H_00E4mmer`, `Mddhhmmss`, `Processlog`). Leave it alone.

## Releasing

The tag comes **before** the installer build, never after. GitVersion derives the assembly version
from the tag, so an installer compiled on an untagged commit contains an executable whose file
version reads something like `1.0.8-4+Branch.master.Sha...` instead of a clean `1.0.8`.

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.8.0 (2026-08-15)** : Short description.`
3. Bump `MyAppVersion` in `Setup/ProcessMonitor-Setup.iss` to the same version, four parts.
4. Commit that, then tag the commit with the plain version number, no `v` prefix (`1.0.7`, `1.0.6`,
   ...). The existing tags are lightweight tags, create new ones the same way.
5. Run `Setup/build-setup-files.bat`, it publishes the tagged commit to
   `src/ProcessMonitor/bin/publish`.
6. Compile `Setup/ProcessMonitor-Setup.iss` with Inno Setup, it writes
   `Setup/ProcessMonitor-Setup.exe`.
7. Push the commits and the tag, then attach `Setup/ProcessMonitor-Setup.exe` to the GitHub release of
   that tag. **Never commit the installer**, `.gitignore` covers it and every committed copy stays in
   the history for good.

Never run the publish or the installer build unless explicitly asked to release.

For step 7 there is no `gh` on this machine. The GitHub API does the job, with the token that
`git push` already uses, so nothing has to be stored anywhere:

```bash
c=$(printf "protocol=https\nhost=github.com\n\n" | git credential fill)
tok=$(printf "%s" "$c" | grep '^password=' | cut -d= -f2-)
id=$(curl -s -X POST -H "Authorization: Bearer $tok" \
  https://api.github.com/repos/SeppPenner/ProcessMonitor/releases \
  -d '{"tag_name":"1.0.9","name":"1.0.9"}' | grep -m1 '"id"' | tr -dc 0-9)
curl -s -X POST -H "Authorization: Bearer $tok" -H "Content-Type: application/octet-stream" \
  --data-binary @Setup/ProcessMonitor-Setup.exe \
  "https://uploads.github.com/repos/SeppPenner/ProcessMonitor/releases/$id/assets?name=ProcessMonitor-Setup.exe"
```

Never print that token, and never write it into a file.

There is no CI configuration in this repository, no `.github` folder and no publish pipeline. The
AppVeyor badge in `README.md` points to a build that is configured outside of the repository. There
is no `Updating.md` and no `HowToUse.md` here, the `README.md` with the two screenshots
(`Screenshot_DE.PNG`, `Screenshot_EN.PNG`) is the only user documentation.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release versions come from tags on exact commits, an amended commit leaves its tag pointing at a
  commit that no longer exists in the branch.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body when
  needed.
- Code comments and comments in project files such as `.csproj` are **always English**, regardless of
  the language used in the conversation.
- **No em dashes or en dashes** (`—`, `–`), neither in prose, commit messages, code comments nor
  documentation. Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies, the `de-DE.xml` values) always use real umlauts and ß,
  never ASCII transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and
  configuration keys stay unchanged where umlauts are technically undesirable.
