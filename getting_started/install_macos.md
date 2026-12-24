---
layout: reference
title: Install TextTest on MacOS
---

# Install TextTest on macOS

First install [Homebrew](https://brew.sh/), and then use it to install a recent version of Python (>=3.9). The TextTest development tools use the GUI toolkit [PyGObject](https://pygobject.gnome.org/), version 3. This is not always straightforward to install on macOS. The preferred way is to use Homebrew: see the [PyGObject instructions for macOS](https://pygobject.gnome.org/getting_started.html#macosx-getting-started). Note: you need version 3 so the command you want is probably `brew install pygobject3 gtk+3`.

Once you have the GUI library installed the [instructions on Linux]({{ site.baseurl }}{% link getting_started/install_linux.md %}) largely apply.

If this installation process fails, my best advice is to instead try out TextTest on a temporary machine on EC2. Follow these instructions to [Install TextTest on Amazon Linux](/reference/install_amazon_linux.html) and connect to it from your Mac.
