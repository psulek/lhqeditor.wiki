### Model version 1

LHQ Editor when launched has model version number `1`.

Model version is used to:

- define structure of `*.lhq` JSON-like file
- tell LHQ Visual Studio extension to use T4 templates to generated code from `*.lhq` file

>**NOTE:**\
> Due to usage of T4 templates, an LHQ extension with `*.lhq` file and model version `1` was limited to Visual Studio IDE only.

### Model version 2

From version `2025.1` of [LHQ Editor VS2022](https://marketplace.visualstudio.com/items?itemName=scalehqsolutions.lhqeditorvs2022) a new model version `2` was introduced to allow code generation from `*.lhq` files without Visual Studio IDE.

- generating code from Visual Studio IDE is still supported
- `*.lhq` files with version `1` will use old **T4 templates** to generate code
  - T4 templates are used only when used within Visual Studio IDE
  - using other app (`LHQ Editor App`, `LHQ.Gen.Cmd.exe` or other) will automatically use new **modern generator**
- `*.lhq` files with version `2` will always use new **modern generator** to generate code

### New features in model v2

Each template has 2 new options:

- Encoding with BOM
  - Flag whenever **UTF8** encoding contains BOM (Byte Order Mark) or not
- Line endings (LF or CRLF)
  - Line endings used when generated files are saved on disk

These new options can be set in `Generate Code Settings` (bottom right in status bar).
> **NOTE:** Only model version `2` supports these new options.

### Modern generator

Modern generator uses `handlebars` templates which are then run via [handlebarsjs](https://handlebarsjs.com/) engine.

>**NOTE:** For now only windows apps are provided (with help of `ChakraCore engine win-x64` which runs handlebarsjs engine)

This approach was chosen to allow code generation to be run on any platform (Windows, Linux, MacOS) in near future and in various  context (brower, nodejs, etc). This can be usufull for CI/CD pipelines, cloud services, vscode extensions, etc.

**Modern generator** now runs from these apps:

- [LHQ Editor VS2022 extension](https://marketplace.visualstudio.com/items?itemName=scalehqsolutions.lhqeditorvs2022)
  - from version `2025.1` and later
  - code is generated automatically after model save in `*.lhq` file editor
- Standalone Desktop application `LHQ Editor App`
  - download `Lhq.App.Setup.msi` from [releases](https://github.com/psulek/lhqeditor/releases)
  - can be installed and run without Visual Studio installed
  - code is generated automatically after model save (configurable)
  - or manually via `Generate Code` button
- Command line utility `LHQ.Gen.Cmd.exe`
  - can be found in folder where `Lhq.App.Setup.msi` is installed
  - code is generated on input `*.lhq` file from command line without any UI interface

### Compatibility

New version of [LHQ Editor VS2022](https://marketplace.visualstudio.com/items?itemName=scalehqsolutions.lhqeditorvs2022) (`2025.1` and later) still supports `*.lhq` files with model version `1` with help of T4 templates to generate code.

For model version `2` , **modern generator** :

- is used to generate code
- is used by all apps (vs2022 extension, desktop app, cmd utility)

#### Obsolete T4 template files (*.lhq.tt)

When model version is upgraded to `2`, any associated T4 template file `*.lhq.tt` are no longer used and can be safely deleted.

For example:

- existing model file `Strings.lhq` with model version `1`
- upgrade file `Strings.lhq` to model version `2`
  - manually in file (property `model.version`)
  - or via UI `Project Setting` dialog
- locate file `Strings.lhq.tt` next to `Strings.lhq` and delete it from disk

### Issues after v2 model upgrade

In case you experience any issues generating code form `*.lhq` files after upgrading to v2 model:
- please report problems to [issues](https://github.com/psulek/lhqeditor/issues)
- and revert back to older v1 model version - [v2023.1](https://github.com/psulek/lhqeditor/releases/tag/v2023.1)
- you need to manually edit *.lhq file and change `model.version` to value `1`.