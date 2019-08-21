# The Pure Programming Language

Pure is a modern-style functional programming language based on term rewriting. It offers equational definitions with pattern matching, full symbolic rewriting capabilities, dynamic typing, eager and lazy evaluation, lexical closures, built-in list and matrix support and an easy-to-use C interface. The interpreter uses [LLVM](http://llvm.org/) as a backend to JIT-compile Pure programs to fast native code.

Pure is the successor of the author's [Q](http://q-lang.sf.net/) language. It offers many new and powerful features and programs run much faster than their Q equivalents. It also integrates nicely with a number of other computing environments, most notably [Faust](Faust), [Pure Data](PureData), [Octave](Octave), [Reduce](Reduce) and [TeXmacs](TeXmacs). A fairly extensive collection of [addon modules](Addons) is available, which makes Pure usable as a compiled scripting language for a variety of purposes.

A little code sample that prints the first 1000 Fibonacci numbers:

    extern int puts(char*);
    do (puts.str) (take 1000 (fibs 0L 1L)) with fibs a b = a : fibs b (a+b) & end;

You can execute this snippet by typing or pasting it at the Pure interpreter prompt. It uses the C `puts` function to do the printing. Note that if you remove the `take 1000`, *all* Fibonacci numbers will be printed (press `Ctrl-C` when you get bored). An explanation of this example can be found in the [Pure manual](https://agraef.github.io/pure-docs/pure.html#lazy-evaluation-and-streams). More examples can be found [here](https://agraef.github.io/pure-docs/pure.html#examples). (This points to the Examples section of the Pure manual which  quickly gives you an idea how Pure programs look like.)

## Supported Systems

Pure is known to work on **FreeBSD**, **GNU/Linux**, **Mac OS X**, and **Windows**. Porting to other POSIX platforms should be a piece of cake. In principle Pure should be able to run on any system which is supported by [LLVM](http://llvm.org/).

## License

[GNU Lesser General Public License V3](http://www.gnu.org/licenses/lgpl.html) or later. Please see the [documentation](https://agraef.github.io/pure-docs/pure.html#copying) for details.

## Documentation and Examples

-   Pure Language and Library Documentation ([html](https://agraef.github.io/pure-docs/), [pdf](https://agraef.github.io/pure-docs/puredoc.pdf), [tarball](https://github.com/agraef/pure-lang/releases/download/pure-0.66/pure-docs-0.66.tar.gz))

    This is the full documentation with all the gory details (currently at 900+ pages). You can also read this as online documentation with the `help` command in the interpreter. This is intended primarily as a reference manual, although you may want to at least skim through [The Pure Manual](https://agraef.github.io/pure-docs/pure.html) to pick up the language. In particular, the [Examples](https://agraef.github.io/pure-docs/pure.html#examples) section of the Pure Manual can be used as a Pure tutorial.

-   There's an alternative set of documentation files ([html](https://agraef.github.io/pure-lang/markdown/index.html), [pdf](https://agraef.github.io/pure-lang/markdown/puredoc.pdf)) generated from [Markdown](https://en.wikipedia.org/wiki/Markdown) with [Pandoc](http://johnmacfarlane.net/pandoc/), but at present it's still a bit experimental and lacks some features of the "official" documentation above. It's also not updated regularly and thus almost surely outdated. (While Markdown may be the way of the future, it has some limitations when creating large collections of interconnected programming manuals, so the Pure documentation still relies on the older [RST](https://en.wikipedia.org/wiki/ReStructuredText) format and Python's [Sphinx](http://sphinx-doc.org) document generation system right now.)

-   Pure Quick Reference ([pdf](https://agraef.github.io/pure-lang/quickref/pure-quickref.pdf))

    This is a quick guide to Pure for the impatient (80+ pages) which explains the most important parts of the language. Includes examples, references, index and an appendix with the Pure grammar and a brief introduction to term rewriting. This is what you should read first if the amount of information in the reference documentation seems overwhelming.  
  
-   The Pure TeXmacs Plugin ([pdf](pure-texmacs.en.pdf))

    A guide to using Pure with [Octave](Octave), [Reduce](Reduce) and [TeXmacs](TeXmacs). Read this if you'd like to use Pure as a scientific computing environment, or if you just want to use TeXmacs as a convenient frontend to Pure.  
  
-   [README](https://github.com/agraef/pure-lang/tree/master/pure/README), [INSTALL](https://github.com/agraef/pure-lang/tree/master/pure/INSTALL) and [NEWS](https://github.com/agraef/pure-lang/tree/master/pure/NEWS) files of the Pure interpreter.

Selected wiki pages:

- [Getting started](GettingStarted): a quick guide to installing and using the Pure interpreter
- The [FAQ](FAQ): frequently asked questions with answers
- [Programming examples](Examples): some typical code examples from the distribution
- [Addons](Addons): an overview of addon modules and libraries for Pure
- [Roadmap](Roadmap): major items to be tackled in future Pure releases

## Mailing List and Chat

Pure development and use is discussed on the
[mailing list](http://groups.google.com/group/pure-lang).
Join us there to discuss Pure and ask whatever questions you have.

We also have a [#pure-lang](irc://irc.freenode.net/pure-lang) IRC channel on [freenode](http://freenode.net/), which is archived [here](https://yanovich.net/pure-lang/) (thanks, yano!). To use this, point your IRC client at irc.freenode.net, or else use the page at http://webchat.freenode.net from your browser.

## Source Code

- [Release tarballs](https://github.com/agraef/pure-lang/releases)
- [Git repository](https://github.com/agraef/pure-lang)
- Old releases at [GoogleCode](http://code.google.com/p/pure-lang/downloads) and even older (historic) releases at [SourceForge](http://sf.net/projects/pure-lang/files/pure/) (the old Pure repository from SourceForge with releases up to 0.8 also has a [mirror](https://github.com/agraef/prehistoric-pure) on Github)

## Packages and Ports

- Windows installers for Pure and several addons are available. Please check the [Pure on Windows](PureOnWindows) wiki page for details.
- [MacPorts](http://www.macports.org/) provides a complete [collection of ports](https://www.macports.org/ports.php?by=category&substr=pure) for Pure and all its addon modules on Mac OS X a.k.a. macOS, maintained by Ryan Schmidt and yours truly. Please check the [Pure on Mac OS X](PureOnMacOSX) wiki page for details.
- A complete set of Pure packages by Björn Lindig, Alastair Pharo and others for [Arch Linux](http://www.archlinux.org/) is available in the [AUR](https://aur.archlinux.org/packages/?SeB=m&K=pure-aur&PP=100). We also provide binary packages on the [Open Build Service](https://build.opensuse.org/) (OBS) in two repositories, [Stable](https://build.opensuse.org/project/show/home:aggraef:arch:pure)  (current releases) and [Rolling](https://build.opensuse.org/project/show/home:aggraef:arch:pure-git) (git packages), please check the [Pure on Arch Linux](ArchPackaging) wiki page for details.
- Packages for various Debian and Ubuntu releases are available in our [OBS Debian/Ubuntu repositories](https://build.opensuse.org/project/show/home:aggraef:pure), please check the [Pure on Debian/Ubuntu](PureOnDebian) wiki page for details.

The following packages and ports are outdated, but we keep the links around so that hopefully someone can pick them up in the future.

- **Outdated** Fedora packages by Michel Salim are available in the usual repositories, see [here](http://koji.fedoraproject.org/koji/packageinfo?packageID=9272).
- **Outdated** openSUSE packages for Pure and some of its modules are maintained at the [openSUSE Build Service](https://build.opensuse.org/project/show/home%3Aroman-neuhauser%3Apure). You can download them [here](http://download.opensuse.org/repositories/home%3A/roman-neuhauser%3A/pure/).
- **Outdated** A FreeBSD port by Zhihao Yuan is available [here](http://www.freshports.org/lang/pure/).

## Pure on the Web

- [pure-lang-extras](http://pure-lang-extras.googlecode.com/) provides additional libraries for Pure as well as a project template for Pure module developers, by Michael Maul.
- [pure-vision](http://pure-vision.googlecode.com/) is an [OpenCV](http://sourceforge.net/projects/opencvlibrary/) module for Pure, by Kay-Uwe Kirstein.
- [Interesting bits](http://www.bluishcoder.co.nz/tags/pure/) of Pure code including an Ogg Vorbis player at [Bluish Coder](http://www.bluishcoder.co.nz/) blog, by Chris Double.
- Other [interesting bits](https://github.com/dubiousjim/unspoiled) of Pure code by dubiousjim, such as an implementation of 2-3 trees and weak references and dictionaries.
- Dogan Ulus' timed regular expression matcher [Montre](https://github.com/doganulus/montre) is written in Pure and C++.
- Alastair Pharo's [pure-opencl](https://bitbucket.org/asppsa/pure-opencl) is an interface to the OpenCL API from Pure.
- An interview about Pure conducted by Nick Mudge can be found [here][blueparen]. (This is an [archive.is](https://archive.is/) capture of a [Wayback Machine](http://web.archive.org) archive of the original site. Unfortunately Nick's [blueparen](http://blueparen.com/) website has disappeared from the web.)
- Other interesting items such as programming modes and syntax highlighting files can be found on the [Grab Bag](GrabBag) page.

[blueparen]: https://archive.is/rwUqQ

## Author

Albert Gräf https://agraef.github.io/  
Dept. of Computer Music  
Johannes Gutenberg University of Mainz (Germany)
