# VpnHood.Net.IpLocations.Assets.Ip2LocationLite

The **IP2Location LITE** country database as an **inert asset package**: data plus MSBuild targets,
and **no compiled code**. Nothing in your codebase can take a reference on it — it is a store of
bytes, not a library.

```xml
<PackageReference Include="VpnHood.Net.IpLocations.Assets.Ip2LocationLite" />
```

That is the whole integration. The package's targets place `IpLocations.zip` where your app's
platform keeps files, and you read it from the asset path **`iplocations/IpLocations.zip`**. That
path is the entire contract between this package and your code.

## Why it is data and not an embedded resource

.NET for Android keeps assemblies **once per CPU architecture**. A 14.6 MB database compiled into a
DLL is therefore carried once per ABI — three or four times over in a multi-ABI package. Placed as
data it is carried once, in the part of the package Android does not split by architecture.

Reading it as a stream rather than a `byte[]` also keeps those 14.6 MB out of the managed heap: the
zip's entries are **stored, not deflated**, so a reader seeks straight to the country it wants.

## Where the file lands

The targets live in `buildTransitive/`, so an app that reaches this package **through** another
package or project gets the file placed just the same, at any depth. Only an **app's** build places
it; a library that merely passes the reference along gets no 14.6 MB copy in its `bin`.

| platform | placed as | where it ends up |
| --- | --- | --- |
| Windows, Linux | `None` + copy-to-output | `iplocations/IpLocations.zip` beside the executable |
| iOS, tvOS, Mac Catalyst | `BundleResource` | `iplocations/IpLocations.zip` in the app bundle |
| Android | `AndroidAsset` | `iplocations/IpLocations.zip` inside the `.apk` |
| Browser (WASM) | nothing | no filesystem to read |

## Reading it

### Windows, Linux, iOS, tvOS, Mac Catalyst

An ordinary file, under `AppContext.BaseDirectory`:

```csharp
var path = Path.Combine(AppContext.BaseDirectory, "iplocations", "IpLocations.zip");
using var zip = new ZipArchive(File.OpenRead(path), ZipArchiveMode.Read);
```

### Android

On Android the asset is **not a file**. It is an entry of the `.apk`, reachable only through
`AssetManager`, and the stream it hands out is forward-only — which `ZipArchive` cannot use,
because it reads the central directory at the end of the file and then seeks back to each entry.

So copy it into memory and read it from there:

```csharp
using var source = context.Assets.Open("iplocations/IpLocations.zip");
var memoryStream = new MemoryStream();
source.CopyTo(memoryStream);
memoryStream.Position = 0;

using var zip = new ZipArchive(memoryStream, ZipArchiveMode.Read);
```

The copy costs the database's full size in memory for as long as you hold it, so open it when a
lookup actually needs it and dispose it afterwards, rather than keeping one alive for the life of
the app.

`AssetManager.OpenFd` will tell you the entry's byte offset and length inside the `.apk`, which
tempts you to read it in place with no copy at all. Two conditions have to hold for that to be
correct: the entry must be **stored rather than deflated**, or there is no file descriptor to open;
and the offset must index into the file you think it does, which is `ApplicationInfo.SourceDir` for
a normal install but not necessarily for one delivered in a split or an asset pack. The second is
the dangerous one — if it is wrong the read does not fail, it returns whatever bytes lie at that
offset. Weigh that before choosing it over a copy.

## What is in the zip

One entry per country, named by its lower-case ISO code (`tr.ips`), holding that country's IP
ranges already sorted and unified. Every entry is stored uncompressed.

In front of the zip, its first 25 bytes, is a stamp naming the build of the data: `VHSTAMP:`, 16
hex digits and a newline. The zip's offsets count it, so a reader that finds the directory from the
end, as `ZipArchive` does, opens the file as it is; one that reads from the start, as Java's
`ZipInputStream` does, finds no entry.

## Licensing — read this before you ship

This package is licensed in **two parts**, because it holds two different kinds of thing.

| part | licence |
| --- | --- |
| `buildTransitive/IpLocations.zip` — the data, converted from IP2Location LITE DB1 | **CC BY-SA 4.0**, credited in the form IP2Location requests |
| the MSBuild targets that place it | LGPL v2.1 |

The CC BY-SA 4.0 text and IP2Location's notice ship inside the package under `licenses/`; the LGPL
text is in `LICENSE`, which also sets out which applies to what and what the conversion changed.

CC BY-SA 4.0 cannot be sublicensed: you receive the data's license from IP2Location's owner,
Hexasoft, directly, and our conversion under the same license. Anyone redistributing the zip or an
adaptation of it carries the **ShareAlike** obligation forward.

### The attribution you owe

IP2Location's own notice for LITE DB1, shipped as `licenses/README_LITE.TXT`, asks every product
that uses the data for this credit **in a reasonably prominent place** — a website footer, an About
or credits page, the app's About screen, or its documentation:

> [Product Name] uses the IP2Location LITE database for IP geolocation. https://www.ip2location.com

Where HTML is available, the phrase may link to https://www.ip2location.com instead
(`uses the IP2Location LITE database for [IP geolocation](https://www.ip2location.com)`); the link
must go there, not to the old lite.ip2location.com.

Referencing this package does **not** discharge that for you. It lands on your product, with your
own name in place of `[Product Name]`. When you redistribute the zip or an adaptation of it, keep
the copyright notice below and name CC BY-SA 4.0 with its URL,
https://creativecommons.org/licenses/by-sa/4.0/.

## Data source

This package includes **IP geolocation data** from [IP2Location LITE](https://www.ip2location.com).
IP2Location LITE DB1 is **Copyright (c) Hexasoft Development Sdn. Bhd.**, licensed under CC BY-SA
4.0; the notice with its years is `licenses/README_LITE.TXT`. IP2Location is a registered trademark
of Hexasoft Development Sdn. Bhd. The data is offered as-is, without warranties of any kind.
