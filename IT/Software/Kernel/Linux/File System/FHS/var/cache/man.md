**Locally formatted manual pages**
***
# Purpose:
This directory provides a standard location for sites that provide a read-only /usr partition, but wish to allow caching of locally-formatted man pages. Sites that mount /usr as writable (e.g., single-user installations) may choose not to use /var/cache/man and may write formatted man pages into the cat`<section>` directories in /usr/share/man directly. We recommend that most sites use one of the following options instead:

- Preformat all manual pages alongside the unformatted versions.
- Allow no caching of formatted man pages, and require formatting to be done each time a man page is brought up.
- Allow local caching of formatted man pages in /var/cache/man.

The structure of /var/cache/man needs to reflect both the fact of multiple man page hierarchies and the possibility of multiple language support. Given an unformatted manual page that normally appears in `<path>`/man/`<locale>`/ man`<section>`, the directory to place formatted man pages in is /var/cache/man/`<catpath>`/ `<locale>`/cat`<section>`, where `<catpath>` is derived from `<path>` by removing any leading usr and/or trailing share pathname components. (Note that the `<locale>` component may be missing.)

Man pages written to /var/cache/man may eventually be transferred to the appropriate preformatted directories in the source man hierarchy or expired; likewise formatted man pages in the source man hierarchy may be expired if they are not accessed for a period of time.

If preformatted manual pages come with a system on read-only media (a CD-ROM, for instance), they must be installed in the source man hierarchy (e.g. /usr/share/man/cat`<section>`). /var/cache/ man is reserved as a writable cache for formatted manual pages.


> [!NOTE] Rationale
> Release 1.2 of this standard specified /var/catman for this hierarchy. The path has been
moved under /var/cache to better reflect the dynamic nature of the formatted man pages. The directory name has been changed to man to allow for enhancing the hierarchy to include post-processed formats other than "cat", such as PostScript, HTML, or DVI.
