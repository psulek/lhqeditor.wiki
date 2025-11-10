# Model Version 3

When model version `v2` was released, it introduced the `handlebars template engine` for templating and the `ChakraCore engine` for executing JavaScript code in C#/.NET applications. It also included built-in JavaScript code to prepare and execute `handlebars templates` and return results to the C# application.

> [!NOTE]
> Read more about v2 changes in [LHQ-Model-v2-Changes](LHQ-Model-v2-Changes).

The motivation for upgrading to model version `v3` was twofold:

1. To create a unified `npm package` that can process `*.lhq` files using `hbs` templates across any host/platform (browser, Node.js, CI builds, Windows applications)
2. To replace the `ChakraCore engine` with the more modern `V8 engine` after discovering that the modern JavaScript constructs used in the package weren't compatible with ChakraCore

## Notable Changes

> [!IMPORTANT]
> Generated string in \*.resx files are encoded differently then previous versions

Previous versions of LHQ model (`v1` and `v2`) uses old __C#__ web enconding of strings.\
As new model (v3) aims to be universal for any OS platform (win / linux / macos) an unified encoding for XML values was chosen which encodes strings differently as __C#__ but same for all OS platforms.

Example:

*Previously* -> `"abc"` was encoded as `&#39;abc&#39;`\
*Now* -> `"abc"` is encoded as `&apos;abc&apos;`

## Breaking Changes

In previous model versions (`v1` and `v2`) generator tried to detect namespace value from `csproj` files associated with `*.lhq` file for C# related templates at stage of running template.

From version `v3` of model, this namespace detection was removed at stage or running template.\
This change affects the following C# code generation templates:

- NetCoreResxCsharp01
- NetFwResxCsharp01
- WinFormsResxCsharp01
- WpfResxCsharp01

### UI editors

Using UI editors supports detection of `Namespace` value in design time.

UI editors:

- LHQ Editor extension for `Visual Studio 2022 / 2026`
- LHQ Editor app (Windows desktop app)
- LHQ Editor for `VS Code`

If generator fails on error `missing namespace value`, an UI editor will try to detect `Namespace` value and save it to template settings if confirmed by user. This check is done only for __C#__ related templates.

> [!NOTE]
> If you are using command line tools or CI/CD builds without UI editors no namespace detection is made, so please make sure that `Namespace` value is set in template settings for __C#__ related templates.
