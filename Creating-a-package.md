*See also: [Creating and using your own repository](Creating-and-using-your-own-repository.md)*

Shoppe stores package information in a file named ``shoppepkg``. This file acts simmilarily to Alpine's ``APKBUILD`` or Arch's ``PKGBUILD``	- it contains the build and installation instructions, but not the package data itself.

To make a package, make your own local repository (see link at the beggining of this page) for testing.

Next, you have to decide which architecture your package is for. If it is architecture independent, the architecture will be ``all``. **TODO: Which architectures are available? The default arch is x86_64, and an architecture detection system is in the works.**

Create a folder with the name of your architecture, then in that folder create a folder named just like your package. If your package supports multiple architectures, make multiple folders like that.

Then, in your newly created package directory, make the shoppepkg file. Now you have to fill in the important info. Use [this file](https://raw.githubusercontent.com/knuxify/shoppe-repos/master/all/shoppe/shoppepkg) as a template.

Assuming you filled the template properly and you added your repository, you should now be able to install the package.

To create a prebuilt package, pass the +pm switch to Shoppe, then move the prebuilt package to your package directory and rename it to ``content.tar.gz``.
