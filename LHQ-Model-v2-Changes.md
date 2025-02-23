### Model version 1

LHQ Editor when launched has model version number `1`.

Model version is used to:

- define structure of `*.lhq` JSON-like file
- tell LHQ Visual Studio extension to use T4 templates to generated code from `*.lhq` file

>**NOTE:**\
> Due to usage of T4 templates, usage of LHQ extension and `*.lhq` file with model version `1` was limited to Visual Studio IDE only.

### Model version 2

From version `2025.1` of [LHQ Editor VS2022](https://marketplace.visualstudio.com/items?itemName=scalehqsolutions.lhqeditorvs2022) a new model version `2` was introduced to allow code generation from `*.lhq` files without Visual Studio IDE.

- generating code from Visual Studio IDE is still supported
- `*.lhq` files with version `1` will use old **T4 templates** to generate code
  - T4 templates are used only when used within Visual Studio IDE
  - using other app (`LHQ Editor App`, `LHQ.Gen.Cmd.exe` or other) will automatically use new **modern generator**
- `*.lhq` files with version `2` will always use new **modern generator** to generate code

### Modern generator

Modern generator uses `handlebars` templates which are then run via native [handlebarsjs](https://handlebarsjs.com/) engine.

>**NOTE:** For now only windows apps are provided (with help of `ChakraCore engine win-x64` which runs handlebarsjs engine)

This approach was chosen to allow code generation to be run on any platform (Windows, Linux, MacOS) in near future and in various  context (brower, nodejs, etc). This can be usufull for CI/CD pipelines, cloud services, vscode extensions, etc.

**Modern generator** now runs from these apps:

- [LHQ Editor VS2022 extension](https://marketplace.visualstudio.com/items?itemName=scalehqsolutions.lhqeditorvs2022)
  - code is generated automatically after model save in `*.lhq` file editor
- Standalone Desktop application `LHQ Editor App`
  - can be installed and run without Visual Studio installed
  - code is generated automatically after model save (configurable)
  - or manually via `Generate Code` button
- Command line utility `LHQ.Gen.Cmd.exe`
  - code is generated on input `*.lhq` file from command line without any UI interface

### Compatibility

New version of [LHQ Editor VS2022](https://marketplace.visualstudio.com/items?itemName=scalehqsolutions.lhqeditorvs2022) (`2025.1` and later) still supports `*.lhq` files with model version `1` , using old T4 templates to generate code.

For model version `2` , **modern generator** :

- is used to generate code
- is used by all apps (vs2022 extension, desktop app, cmd utility)

#### Obsolete T4 template files (*.lhq.tt)

When model version is upgraded to `2`, any associated T4 template file `*.lhq.tt` are no longer used and can be safely deleted.

For example if your model file is named `Strings.lhq` file `Strings.lhq.tt` is not used anymore and can be safely deleted if model file version is upgraded to `2`.
