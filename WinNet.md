# Installation instructions

The source code for WinNet can be downloaded from [GitHub](https://github.com/nuc-astro/WinNet):

After downloading the code, the procedure to install it will depend on the type operating system of your machine. See the _Prerequisits_ section of the **First Steps** page in [WinNet Documentation Website](https://nuc-astro.github.io/WinNet/index.html).

WinNet development work has been done mostly within Linux environments, and the installation is most straightforward in those cases.

It can run in Mac and Windows computers with different degrees of customization and installation of additional tools (e.g. compilers, python). A more convenient solution for these systems can be to install and run WinNet within a [Docker](https://en.wikipedia.org/wiki/Docker_(software)) container. Instructions on how to install and run WinNet with Docker are available in the [GitHub Packages](https://nuc-astro.github.io/WinNet/DockerUsage.html) page.

It is preferable to use the `ifort` compiler (Intel) along with the MKL libraries (they are needed to do the linear algebra calculations), which can be downloaded from [here](https://www.intel.com/content/www/us/en/developer/tools/oneapi/base-toolkit-download.html?packages=cpp-essentials&cpp-essentials-os=windows&cpp-essentials-win=offline).


# Getting started

The [First Steps](https://nuc-astro.github.io/WinNet/index.html) in WinNet's website describe how to run test examples once you have installed the code.

_How it Works_ and _Input Files_ are two other pages with important information to understand the basic functions and tools of the reaction network code.

In case you want to learn more about reaction network calculations, you can check these [notes](https://psaltisa.github.io/teaching/reaction-networks)!

# Detailed documentation

Detailed technical information is available in the various pages of the [WinNet Documentation Website](https://nuc-astro.github.io/WinNet/index.html).

The article _The Nuclear Reaction Network WinNet_ by [Reichert et al. 2023](https://ui.adsabs.harvard.edu/abs/2023arXiv230507048R/abstract) provide a good description of the basic principles behind nuclear reaction networks and how they are implemente in WinNet.  As described in the README file of WinNet's GitHub, this is the article to cite when publishing any results obtained with WinNet.

# Extended capabilities

In case your project requires to change many reaction rates by a constant factor (*e.g.* an MC sensitivity study), a small modification (patch) on the source code is required. Ask [Thanassis](mailto:psaltis.tha@duke.edu) about it!