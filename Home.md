**Warning:** We've just migrated the wiki from the old location, so the formatting is quite broken.

# Linux Network Stack Test
The goal of this project is to provide a tool for network regression and performance testing focused mainly on bonding, bridging, VLAN and MAC-VLAN devices. But it can be used for ordinary network devices as well.

The main advantage this tool gives to a developer is an ability to automatically test hundreds of network setups involving not only machines but also managed switches without the necessity to configure each machine separately.

## License, Source
* LNST is licensed under the GPL, version 2
* [git on fedorahosted.org](http://git.fedorahosted.org/git/?p=lnst.git)

## Communicate
* LNST is shared, designed, built, supported, and maintained by the people who use it, you are all part of our community.
* Comments, questions, bugs, feedback, ideas, help requests? We'd love to hear from you!
* The development [mailing list](https://fedorahosted.org/mailman/listinfo/lnst-developers) - if you are submitting code, please join it.
* We are on **IRC**: [#lnst @ freenode.net](irc://irc.freenode.net#lnst)

## Learn
* **1. About LNST:**
  * [[Introductory Guide]] - Detailed overview of how LNST works
  * [[Quick Start Guide]] - Practical walk-through to get you started
  * [[Documentation/FAQ|FAQ]] - Can LNST do this? Frequently asked questions
* **2. Deploying LNST:**
  * [[Documentation/Install|Installation Guide]] - From the RPM package or installing from source
  * [[Documentation/MachinePool|Set Up Your Machine Pool]] - How to set up your test machines
  * [[Documentation/Configuration|Configure LNST]] - How to configure both lnst-ctl and lnst-slave
* **3. Using LNST To Test:**
  * [[Documentation/Recipes|How To Structure LNST Recipes]] - Walk-through guide, best practices
  * [[Documentation/Invocation|LNST Invocation]] - How to execute the recipes, where to collect test results
  * [[QuickGuides|Quick Guides]] - Brief and practical demonstrations of various capabilities of LNST recipes for the impatient
  * [[Tests|Test Modules]] - Test modules distributed with the LNST package
* **4. Advanced Topics:**
  * [[Documentation/RecipeXMLFormatReference|Recipe XML Format]] - Complete description of the syntax used in LNST recipes
  * [[Documentation/MachineConfigXMLFormatReference|Machine Config XML Format]] - Complete description of the syntax used in Machine Configs
  * [[Documentation/TestModules|Creating Your Own Test Modules]] - Complete guide on how to create your own Test Module
  * [[Documentation/TestTools|Using Third-party Test Tools With LNST]] - How to use the test tools capability of LNST
  * [[Documentation/Colouring|Terminal Output Colouring]] - How to use configure and use coloured terminal output in LNST
  * [[Documentation/Virtualization|Virtualization With LNST]] - Incomplete
  * [[Documentation/Beaker|Beaker Integration]] - Incomplete
  * [[Documentation/DevelInfo|Developer information]] - Incomplete

## Download
* Current development snapshot
  * [lnst-0.1 devel](https://git.fedorahosted.org/cgit/lnst.git/commit/?id=269de0a)
* **RPM** packages for **Fedora 18**
  * [lnst-ctl-0.1-0.6-20130717git.rpm](http://kojipkgs.fedoraproject.org//packages/lnst/0.1/0.6.20130717git.fc18/noarch/lnst-ctl-0.1-0.6.20130717git.fc18.noarch.rpm) - controller
  * [lnst-slave-0.1-0.6-20130717git.rpm](http://kojipkgs.fedoraproject.org//packages/lnst/0.1/0.6.20130717git.fc18/noarch/lnst-slave-0.1-0.6.20130717git.fc18.noarch.rpm) - slave
  * [lnst-0.1-0.6-20130717git.rpm](http://kojipkgs.fedoraproject.org//packages/lnst/0.1/0.6.20130717git.fc18/noarch/lnst-0.1-0.6.20130717git.fc18.noarch.rpm) - dependency for lnst-ctl and lnst-slave
* **RPM** packages for **Fedora 19**
  * [lnst-ctl-0.1-0.6-20130717git.rpm](http://kojipkgs.fedoraproject.org//packages/lnst/0.1/0.6.20130717git.fc19/noarch/lnst-ctl-0.1-0.6.20130717git.fc19.noarch.rpm) - controller
  * [lnst-slave-0.1-0.6-20130717git.rpm](http://kojipkgs.fedoraproject.org//packages/lnst/0.1/0.6.20130717git.fc19/noarch/lnst-slave-0.1-0.6.20130717git.fc19.noarch.rpm) - slave
  * [lnst-0.1-0.6-20130717git.rpm](http://kojipkgs.fedoraproject.org//packages/lnst/0.1/0.6.20130717git.fc19/noarch/lnst-0.1-0.6.20130717git.fc19.noarch.rpm) - dependency for lnst-ctl and lnst-slave
* **Python Package Index**
  * [lnst-20130717git](https://pypi.python.org/pypi/lnst/git)

# People
* **Jiří Pírko** (jpirko) – author of the project, kernel developer
* **Jiří Župka** (jzupka) – contributor,  framework infrastructure implementation, quality engineer
* **Jan Tluka** (jtluka) – contributor, test development, Beaker integration, quality engineer
* **Radek Pazdera** (rpazdera) - contributor, framework infrastructure implementation, test development, quality engineer
* **Ondrej Lichtner** (olichtne) - contributor, framework infrastructure implementation, quality engineer
