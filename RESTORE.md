# Restoration / Restauration

## Sources and tools

Clone this repository on Windows, then enter its root. The four files in `src/` include the plugin interface declarations; neither the full Notepad++ source tree nor the plugin template is needed for compilation. There are no package dependencies, lockfiles, database, migrations or external backend services.

Use Visual Studio 2019 Build Tools with **Desktop development with C++**, the x64 MSVC toolset and Windows SDK. The backup verification uses the already installed MSVC **14.29.30133** and Windows SDK **10.0.19041.0**. No SDK installation or download was performed. Other compiler versions remain unverified. The upstream README reports Notepad++ **8.6** compatibility; the backup does not establish a new host compatibility result.

Open **x64 Native Tools Command Prompt for VS 2019**, enter the cloned directory, and run:

```cmd
build.bat
```

The script pauses after completion. Expected output: `bin/AutoLangSwitcher.dll` copied to `release/AutoLangSwitcher.dll`; intermediate files go to `obj/`. Build outputs are ignored. Close Notepad++ before copying the rebuilt DLL to `plugins/AutoLangSwitcher/AutoLangSwitcher.dll`, then restart the host. Do this in a disposable Notepad++ profile first. The historical prebuilt DLL remains available at the commit pinned by the README download links; new source snapshots do not track regenerated binaries.

## Configuration and personal data

The plugin asks Notepad++ for its plugins configuration directory using `NPPM_GETPLUGINSCONFIGDIR`, then creates `AutoLangSwitcher_Config.ini`. The usual installed-profile location is `%APPDATA%/Notepad++/plugins/config/`; portable installations can use another directory. Use **Plugins > AutoLangSwitcher > Set Current as Default** to generate settings after selecting the desired language. **Disable / Reset Config** writes `TargetLanguageID=-1`.

The optional shared UDL is tracked at `release/Langue-Perso-1.xml`; import it via **Language > User Defined Language > Define your language > Import** before selecting it as default. Personal UDL definitions, editor settings, open documents and sessions are not part of this source repository. Back up the actual Notepad++ profile separately if those must survive a machine loss. No user INI or personal profile was found inside the audited project directory.

## Verification limits

The backup procedure compiles the clean exported source using the above installed compiler, inspects the x64 DLL and exported Notepad++ entry points, parses the shared XML, and checks local Markdown links. It does not install or load the plugin into the user's running editor. There is no automated runtime test suite. Host event ordering, manual language changes, UDL selection and restored editor sessions require an interactive test in a disposable profile.

The source's historical debugging comments differ from current event handlers and `messageProc`; this backup preserves program behavior. The README declares AGPL-3.0; no standalone license file was present in the existing repository. The author should supply the intended license text in a future licensing change.
