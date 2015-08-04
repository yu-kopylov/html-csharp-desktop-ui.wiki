# Browser Components

## Chromium Embedded Framework (CEF)

[CEF](https://bitbucket.org/chromiumembedded/cef) has a built in developer tools.

CEF should also support Web Components (I did not test that). Not many browsers support them for now (see: [Are We Componentized Yet?](http://jonrimmer.github.io/are-we-componentized-yet/)).

Currently, CEF looks like a best choice for an embedded browser.
As a drawback, it requires a lot of native binaries.

CEF has two main .NET wrappers: [CefSharp](https://github.com/cefsharp/CefSharp) and [CefGlue](http://www.bytebucket.org/xilium/xilium.cefglue/wiki/Home).

### CefSharp
CefSharp is a good CEF wrapper for Windows application. It comes with NuGet packages. And work almost out of the box.
Unfortunately, it does not support Mono/Linux.
That probably will not change in nearest future (see [Mono Support?](https://github.com/cefsharp/CefSharp/issues/114)).

### CefGlue
CefGlue supports Mono, but it is broken on Linux (see [Linux Support](http://www.bytebucket.org/xilium/xilium.cefglue/issues/108/linux-support)). I think that there is a good chance that this problem will be solved.

Unlike CefSharp, CefGlue does not have NuGet package and requires you to download and copy a lot of CEF binaries manually.

## System.Windows.Forms.WebBrowser (Mono)
On Linux this component relies on libgluezilla, which was removed from Linux repositories and discouraged to use (see [Doesn't work after dropping libgluezilla](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=694948)).  

## webkit-sharp (Mono)
This component works on Linux. I tested it on Linux Mint 17.2 Rafaela.

This component seems obsolete and does not allow much customisation. In particular, it does not allow to replace its network code for obtaining web content.
