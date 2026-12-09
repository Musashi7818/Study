---
tags:
  - LinuxDistro
---



![Arch|657](https://external-content.duckduckgo.com/iu/?u=http%3A%2F%2Flinuxfreedom.com%2Fimages%2FArchlinuxLogo2.png&f=1&nofb=1&ipt=8c49216cc386fdcdd1fba30871476570f25e7e3daae482606381f07543b780c3)

***
# What is:
Arch [[Linux]] is a n independently developed, x86-64 general-purpose [[GNU]]/[[Linux]] distribution that strives to provide the latest stable versions of most software by following a  rolling release model. The default installation is a minimal base system, configured by the user to only add what is purposely required.
# Principles:

## Simplicity:
[[Arch]] [[Linux]] defines simplicity as without unnecessary additions or modifications. It ship software as released by the original developers-upstream-with minimal distribution-specific downstream changes. Patches not accepted by the upstream are avoided, and [[Arch]]'s downstream patches consist almost entirely of backported bug fixes that are obsoleted by the project's next release.

In a similar fashion, [[Arch]] ships the configuration files provided by upstream with changes limited to distribution-specific issues like adjusting the system file paths.  It does not add automation features such as enabling a service simply because the package was installed. Packages are only split when compelling advantages exist, such as to save disk space in particularly bad cases of waste.

[[Arch]] [[Linux]] official packages do not provide system-wide [[GUI]] configuration utilities (i.e. there is neither a [[GUI]] installation wizard nor a [[GUI]] system configuration tool, and [[Arch]] as a distribution does not promote [[GUI]] tools for system configuration), encouraging users to perform most system configuration from a command-line shell and a text editor.


## Modernity:
[[Arch]] [[Linux]] strives to maintain the latest stable release versions of its software as long as systemic package breakage can be reasonably avoided. It is based on a rolling-release system, which allows a one-time installation with continuous upgrades.

[[Arch]] [[Linux]] incorporates the latest available [[Kernel]]s as well as features available to [[GNU]]/[[Linux]] users, including:
- the [[systemd]] [[InitSys]].
- modern [[Filesystem]].
- [[LVM2]]
- software [[RAID]].
- udev suport.
- initcpio (with mkinitcpio).
[[Arch]] [[Linux]] does not keep using ancient things if there are modern, future-proof, and better options.

## Pragmatism:
[[Arch]] is a pragmatic distribution rather than an ideological one-the principles here are only useful guidelines. Ultimately, design decisions are made on a case-by-case basis through developer consensus. Evidence-based technical analysis and debate are what matter, not politics or popular opinion.

The large number of packages and build scripts in the various Arch Linux repositories offer free and open source software for those who prefer it, as well as proprietary software packages for those who embrace functionality over ideology.

## User centrality:
Whereas many [[GNU]]/[[Linux]] [[Distro]] attempt to be more **user-friendly**, [[Arch]] [[Linux]] has always been, and shall always remain **user-centric**:

- The [[Distro]] is intended to fill the needs of those contributing to it, rather than trying to appeal to as many users as possible.
- It is targeted at the proficient [[GNU]]/[[Linux]] user, or anyone with a do-it-yourself attitude who is willing to read the documentation, and solve their own problems.

All users are encouraged to participate and contribute to the distribution. Reporting and helping fix bugs is highly valued and patches improving packages or the core projects are very appreciated: [[Arch]] developers are volunteers and active contributors will often find themselves becoming part of the team. [[Arch]] can freely contribute packages to the *Arch User Repository*, improve the *ArchWiki documentation*, provide technical assistance to others or just exchange opinions in the forums, mailing lists, or IRC channels. [[Arch]] [[Linux]] is the [[OS]] of choice for many people around the globe, and there exist several international communities thet offer help and provide documentation in many different languages.

## Versatility:
Arch Linux is a general-purpose distribution. Upon installation, only a command-line environment is provided; rather than tearing out unneeded and unwanted packages, the user is offered the ability to build a custom system by choosing among thousands of high-quality packages provided in the official repositories for the x86-64 architecture.

Arch is a rolling-release model backed by `pacman`, a lightweight, simple and fast package manager that allows for continuously upgrading the entire system with one command. Arch also provides the Arch build system, a ports-like system to make it easy to build and install packages from source, which can also be synchronized with one command. In addition, the _Arch User Repository_ contains many thousands of community-contributed `PKGBUILD` scripts for compiling installable packages from source using the `makepkg` application. It is also possible for users to build and maintain their own custom repositories with ease.

# History:
The Arch community has grown and matured to become one of the most popular and influential Linux distributions, also testified by the [attention and review](https://wiki.archlinux.org/title/Arch_Linux_press_coverage "Arch Linux press coverage") received over the years.

Apart from [select exceptions](https://lists.archlinux.org/archives/list/arch-dev-public@lists.archlinux.org/thread/RIZSKIBDSLY4S5J2E2STNP5DH4XZGJMR/), Arch developers remain unpaid, part-time volunteers, and there are no prospects for monetizing Arch Linux, so it will remain free in all senses of the word. Those curious to peruse more detail about Arch's development history can browse the [Arch entry in the Internet Archive Wayback Machine](https://web.archive.org/web/*/archlinux.org) and the [Arch Linux News Archives](https://archlinux.org/news/).

## The early years

[Judd Vinet](https://archlinux.org/people/developer-fellows/#judd)—a Canadian programmer and occasional guitarist—began developing Arch Linux in early 2001. Its first formal release—Arch Linux 0.1—was on 2002-03-11. [Inspired](https://distrowatch.com/dwres.php?resource=interview-arch) by the elegant simplicity of [Slackware](https://en.wikipedia.org/wiki/Slackware "wikipedia:Slackware"), [BSD](https://en.wikipedia.org/wiki/Berkeley_Software_Distribution "wikipedia:Berkeley Software Distribution"), [PLD Linux](https://www.pld-linux.org/) and [CRUX](https://en.wikipedia.org/wiki/CRUX "wikipedia:CRUX"), and yet disappointed with their lack of package management at the time, Vinet built his own distribution on similar principles as those distributions. But, he also wrote a package management program called [pacman](https://wiki.archlinux.org/title/Pacman "Pacman"), to automatically handle package dependency resolution, installation, removal, and upgrades.

## The middle years

The early Arch community grew steadily, as evidenced by [this chart of forum posts, users, and bug reports](https://wiki.archlinux.org/images/6/64/Archstats2002-2011.svg "Archstats2002-2011.svg"). Moreover, it was from its early days known as [an open, friendly, and helpful community](https://www.osnews.com/story/4827).

## Birth of the ArchWiki

On [2005-07-08](https://wiki.archlinux.org/title/Special:PermanentLink/5 "Special:PermanentLink/5") the [ArchWiki](https://wiki.archlinux.org/title/ArchWiki "ArchWiki") was first set up on the [MediaWiki](https://www.mediawiki.org/wiki/MediaWiki "mw:MediaWiki") engine.

## The dawning of the age of Aaron Griffin

In late 2007, [Judd Vinet](https://archlinux.org/people/developer-fellows/#judd) retired from active participation as an Arch developer, and [smoothly transferred](https://bbs.archlinux.org/viewtopic.php?id=38024) the reins over to American programmer [Aaron Griffin](https://archlinux.org/people/developer-fellows/#aaron), also known as Phrakture.

The [Official Arch Linux Logo Contest](https://bbs.archlinux.org/viewtopic.php?id=38051)—see the [submissions](https://pkgbuild.com/~jelle/logo-contest/)—took place at the same time.

## Arch Install Scripts

The 2012-07-15 release of the installation image [deprecated](https://archlinux.org/news/install-media-20120715-released/) the menu-driven _Arch Installation Framework_ (AIF) in favor of the _Arch Install Scripts_ ([arch-install-scripts](https://archlinux.org/packages/?name=arch-install-scripts)).

## The systemd era

Between 2012 and 2013 the traditional [UNIX System V](https://en.wikipedia.org/wiki/UNIX_System_V "wikipedia:UNIX System V") init system was replaced by [systemd](https://wiki.archlinux.org/title/Systemd "Systemd").[1](https://archlinux.org/news/install-medium-20121006-introduces-systemd/) [2](https://archlinux.org/news/systemd-is-now-the-default-on-new-installations/) [3](https://archlinux.org/news/end-of-initscripts-support/) [4](https://archlinux.org/news/final-sysvinit-deprecation-warning/)

## Drop of i686 support

On 2017-01-25 it was [announced](https://archlinux.org/news/phasing-out-i686-support/) that support for the [i686](https://en.wikipedia.org/wiki/P6_\(microarchitecture\) "wikipedia:P6 (microarchitecture)") architecture would be phased out due to its decreasing popularity among the developers and the community. By the end of November 2017, all i686 packages [were removed](https://archlinux.org/news/the-end-of-i686-support/) from the mirrors.

## Review of Project Leader role and election

At the start of 2020, in a team effort the Arch Linux staff devised a new process for determining future leaders, documented in [DeveloperWiki:Project Leader](https://wiki.archlinux.org/title/DeveloperWiki:Project_Leader "DeveloperWiki:Project Leader").

As [Aaron Griffin](https://archlinux.org/people/developer-fellows/#aaron) had decided to step down from his role, a poll was held to elect a new person to replace him, and on 2020-02-24 its results were [published](https://archlinux.org/news/the-future-of-the-arch-linux-project-leader/), making the election of [Levente Polyak](https://archlinux.org/people/developers/#anthraxx) official.

## The GitLab era

In [May 2023](https://archlinux.org/news/git-migration-completed/), Arch Linux migrated its packaging infrastructure to a self-hosted [GitLab](https://gitlab.archlinux.org/) instance. Besides [internal changes and innovations](https://about.gitlab.com/blog/migrating-arch-linux-packaging-infrastructure-gitlab/#benefits-of-a-journey-with-gitlab), this also resulted in splitting the [testing](https://wiki.archlinux.org/title/Testing "Testing") repository into [core-testing](https://wiki.archlinux.org/title/Core-testing "Core-testing") and [extra-testing](https://wiki.archlinux.org/title/Extra-testing "Extra-testing"), the [staging](https://wiki.archlinux.org/title/Staging "Staging") repository into _core-staging_ and _extra-staging_, and finally _community_ has been merged into [extra](https://wiki.archlinux.org/title/Extra "Extra").

Several months later, in [November 2023](https://lists.archlinux.org/hyperkitty/list/arch-dev-public@lists.archlinux.org/thread/WYXDTJ3TR2DWRQCDZK44BQDH67IDVGTS/), the old [Flyspray](https://wiki.archlinux.org/title/Flyspray "Flyspray") bug tracker [bugs.archlinux.org](https://bugs.archlinux.org/) was migrated to [gitlab.archlinux.org](https://gitlab.archlinux.org) and its collaboration features—issues and merge requests—were opened to the public. For archiving reasons there remains a static copy of the old bug tracker, so that links—for example the randomly picked [FS#56716](https://bugs.archlinux.org/task/56716)—are still valid.