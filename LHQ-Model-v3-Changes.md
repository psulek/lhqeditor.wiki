### Model Version 3

When model version `v2` was released, it introduced the `handlebars template engine` for templating and the `ChakraCore engine` for executing JavaScript code in C#/.NET applications. It also included built-in JavaScript code to prepare and execute `handlebars templates` and return results to the C# application.

> [!NOTE]
> Read more about v2 changes in [LHQ-Model-v2-Changes](LHQ-Model-v2-Changes).

The motivation for upgrading to model version `v3` was twofold:

1. To create a unified `npm package` that can process `*.lhq` files using `hbs` templates across any host/platform (browser, Node.js, CI builds, Windows applications)
2. To replace the `ChakraCore engine` with the more modern `V8 engine` after discovering that the modern JavaScript constructs used in the package weren't compatible with ChakraCore

#### Notable Changes

__String encodings in \*.resx files__

Previous versions of LHQ model (1,2) uses old C# web enconding of strings. Now this encoding is replaced with simple char encodings.

Example:

*Previously* -> `"abc"` was encoded as `&#39;abc&#39;`\
*Now* -> `"abc"` is encoded as `&apos;abc&apos;`

#### Breaking Changes

Model `v3` removes the automatic namespace detection from `csproj` files associated with `*.lhq` files. This change affects the following C# code generation templates:

- NetCoreResxCsharp01
- NetFwResxCsharp01
- WinFormsResxCsharp01
- WpfResxCsharp01

Starting with `v3`, the `Namespace` value must be explicitly defined in the `Csharp` section of template settings within the `*.lhq` file.

This change was necessary because the automatic namespace detection was only viable when running on Windows within Visual Studio IDE as an extension. The detection mechanism couldn't function reliably on other platforms (Node.js, browser).

> [!IMPORTANT]
> The code generator will raise an error if executed against an `*.lhq` file that doesn't specify the `Namespace` value in its `Csharp` template settings.

> [!NOTE]
> Using UI apps (either `LHQ Editor App` or `LHQ Editor extension for Visual Studio` will try to detect this `namespace value` after generator fails on `missing namespace value`.
