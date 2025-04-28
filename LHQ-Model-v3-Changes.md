### Model Version 3

Only few weeks ago, model version `v2` was released which utilize `handlebars template engine` for templating together with `ChakraCore engine` for C#/NET application to execute JS code. This version has buildin JS code that prepare and execute `handlebars templates` and return result into C# app.

> [!NOTE]
> Read more about v2 changes in [LHQ-Model-v2-Changes](LHQ-Model-v2-Changes).

Reason for update model version again (`v3`) was to be able to have one single `npm package` that will prepare/run `hbs` templates against `*.lhq` files on any host/platform (eg: browser / nodejs / CI build / windows app).

When npm package `lhq-generators` was completed i realize that modern JS constructs i use , cannot be handled using `ChakraCore engine`.\
So second reason to update model to `v3` was to change JS engine from `ChakraCore engine` to `V8 engine` to be used by windows apps.

#### Breaking changes

Model `v3` removes automatic detection of `namespace` value from `csproj` files associated with `*.lhq` file.\
This affects templates that generates C# code:

- NetCoreResxCsharp01
- NetFwResxCsharp01
- WinFormsResxCsharp01
- WpfResxCsharp01

From `v3` this `Namespace` value must be provided in `Csharp` section of template settings in `*.lhq` file.

> [!IMPORTANT]
> Reason for removing automatic of `namespace` value is that detection routine was viable only on windows OS within VS IDE as extension. In other hosts/platforms (eg: nodejs / browser) it was not possible to detect `namespace` value from `csproj` file. This is why this feature was removed.

> [!WARNING]
> Executing code generator against `*.lhq` file that does not set `Namespace` value in `Csharp` section of template settings will result in error.