#### Goals:

- packages that can be installed by the user using a single command, without visiting a sebsite.
- piggyback onto rubygems for packaging, distribution and dependency management.
- provide packages with some hooks for manipulating lilypond, such as locating the lilypond install directory, changing the lilypond include search path etc.
- installation of lilypond itself and management of lilypond versions.
- using rubygems as the basis also allows adding custom binary scripts to packages, e.g. a <code>ly2mei</code> binary for an <code>mei</code> package.

#### Implementation:

- The installation of packages (including installation of lilypond itself) will be handled by a ruby gem called <code>lypack</code>.
- the lypack gem will include a binary script called <code>lypack</code> which will be used to manage packages. Sample usage:

```bash
# lilypond installation
lypack install lilypond # install latest stable version of lilypond
lypack install lilypond --unstable # install latest unstable version of lilypond
lypack install lilypond -v2.19.3 # install specific version of lilypond
lypack uninstall lilypond # if multiple versions exist, ask which version to remove
lypack uninstall lilypond --all # remove all versions of lilypond
lypack list lilypond # list all installed versions of lilypond
lypack search lilypond # list all remotely available versions of lilypond
lypack use lilypond -v2.19.3 # use specific installed version of lilypond (sets ~/bin/lydown symlink)

# lilypond packages
lypack list # list all installed packages
lypack list open # list all installed packages whose name contains 'open'
lypack search font # list all available packages whose name contains 'font'
lypack install emmentaler-font # install the emmentaler font package
lypack install openlilylib # install the openlilylib code, making it available using a single 
```

- lypack also provides a ruby API for changing lilypond's search path, for installing fonts inside a lilypond installation, etc.

#### Package implementation:

- a ruby gem with a name prefixed by <code>ly-pkg-</code>, e.g. <code>ly-pkg-openlilylib</code>
- the package can depend on <code>lypack</code> if it needs to use the lypack API to install stuff.
- it includes a <code>lypack_files</code> directory with the following structure:

```
lypack_files
  fonts # fonts go here
    ...
  lib # lib (includable) files go here
```

- <code>lypack_files/</code>

- the <code>lypack_files</code> directory must be in the gemspec file for the ruby gem.