This document is outdated and not valid anymore. For an in-progress spec for the lilypond package manager [[look here|Lilypond-package-manager-spec]].

#### Goals:

- packages that can be installed by the user using a single command, without visiting a website.
- piggyback onto rubygems for packaging, distribution and dependency management.
- provide packages with some hooks for manipulating lilypond, such as locating the lilypond install directory, changing the lilypond include search path etc.
- installation of lilypond itself and management of lilypond versions.
- using rubygems as the basis also allows adding custom binary scripts to packages, e.g. a <code>ly2mei</code> binary for an <code>mei</code> package.

#### The user's point of view

Basic usage:

```bash
# lilypond installation
lypack install lilypond # install latest stable version of lilypond
lypack install lilypond@unstable # install latest unstable version of lilypond
lypack install lilypond@2.19.3 # install specific version of lilypond
lypack uninstall lilypond # if multiple versions exist, ask which version to remove
lypack uninstall lilypond --all # remove all versions of lilypond
lypack list lilypond # list all installed versions of lilypond
lypack search lilypond # list all remotely available versions of lilypond
lypack use lilypond@2.19.3 # use specific installed version of lilypond (sets ~/bin/lydown symlink)

# lilypond packages
lypack list # list all installed packages
lypack list open # list all installed packages whose name contains 'open'
lypack search font # list all available packages whose name contains 'font'
lypack install emmentaler-font # install the emmentaler font package
lypack install openlilylib # install the openlilylib code, making it available using a single 

lypack install lilyjazz@0.1 # install a specific version
lypack install git://github.com/openlilylib/scholarly.git # install from git repository
lypack install github.com/openlilylib/scholarly # install from git repository, maybe?
lypack install github.com/openlilylib/scholarly@0.3 # install from git repository, specific tag/version

```

Including packages in a lilypond file:

```lilypond
\loadPackage "lilyjazz"
\loadPackage "scholarly@0.2" % load specific version
```

A special lypack command can be used to automatically install the correct lilypond version and all required packages by parsing the lilypond file for <code>\version</code> and <code>\loadPackage</code> commands, then invoke lilypond on the input file:

```bash
lypack compile test.ly
```

To do the same without invoking lilypond:

```bash
# use some random verb that goes with water lilies :-)
lypack plant test.ly
```

#### Implementation:

- The installation of packages (including installation of lilypond itself) will be handled by a ruby gem called <code>lypack</code>.
- the lypack gem will include a binary script called <code>lypack</code> which will be used to manage packages. Sample usage:

- lypack also provides a ruby API for querying the lilypond install path, installing hooks stock lilypond installations, installing fonts inside a lilypond installation, etc.

#### Package implementation:

- a ruby gem with a name prefixed by <code>ly-pkg-</code>, e.g. <code>ly-pkg-openlilylib</code>
- the package can depend on <code>lypack</code> if it needs to use the lypack API to install stuff.
- it includes a <code>lypack_files</code> directory with the following structure:

```
lypack_files
  fonts # fonts go here
    ...
  lib # lib (includable) files go here
    ...
```

- <code>lypack_files/</code>

- the <code>lypack_files</code> directory must be in the <code>.gemspec</code> file for the ruby gem.


#### File locations

All lypack configuration will be stored in <code>~/.lypack</code>. The actual gems will be stored wherever ruby gems are stored, depending on the user's setup. For fonts, lydown will create symlinks from <code>lypack_files/fonts/*</code> to lilypond's <code>share/lilypond/current/fonts/</code>. For lib files, 

```
.lypack
  loader.ly
  packages
    lilypond
      2.18.12
        ...
      2.19.30
        ...
    openlilylib
      0.11
        ...
    lilyjazz
      0.2
        ...
```

#### How lypack will hook into lilypond

Lypack will need to hook into <code>share/lilypond/current/ly/init.ly</code>, inserting the following before the call to <code>\maininput</code> that processes the user's source files:

```lilypond
\include ".lypack/loader.ly"
```

The <code>loader.ly</code> file should define a macro called <code>\package</code>, that should be used to load packages. So a user could write:

```liypond
\package "openlilylib"
```

#### Writing a package

Since a lilypond should involve (at least in most cases) writing lilypond code rather than ruby code, lypack can perhaps offer commands to create packages. So a package author could write one or more lilypond files, for example:

```
  mypack.ly
  ...
  lypack.yaml
```

The <code>lypack.yaml</code> file is a manifest containing some info on the package such as its name, the name of the author, a version and other basic stuff that is needed in order to publish a package. Lypack could offer a <code>package</code> command to generate a <code>.gemspec</code> or <code>.gem</code> file, and a <code>publish</code> command to push the gem to rubygems.org. The only thing to remember is that gem publishers need to be signed up on the rubygems website, and need to store their credentials locally.

#### Installing from a git repository

For installing from a git repository, we can use the same strategy employed by bundler: clone the repository, compile the <code>.gemspec</code> file, then install the resulting <code>.gem</code> file. From the user's side, the package reference could also be a git URL, e.g. <code>git://github.com/openlilylib/scholarly.git</code>. Specifying a version tag is also possible by specifying it as the version: <code>git://github.com/openlilylib/scholarly.git@0.2</code>. A shortcut could be supported by eliminating the protocol prefix and the <code>.git</code> suffix: <code>github.com/openlilylib/scholarly</code>