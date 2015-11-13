Ditch ruby gems, just use git for distribution.

#### User interface:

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
lypack install git://github.com/openlilylib/scholarly.git # install from git repository
lypack install github.com/openlilylib/scholarly # install from git repository, maybe?
lypack install github.com/openlilylib/scholarly@0.3 # install from git repository, specific tag/branch
lypack install openlilylib/lilyjazz@0.1 # install a specific version from Github
```

Including packages in a lilypond file:

```lilypond
\loadPackage "openlilylib/lilyjazz"
\loadPackage "github.com/openlilylib/scholarly@0.2" % specific version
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

#### Developer interface

The package repository should include a <code>lypackage.json</code> file with the following structure:

```json
{
  "package_name": "lilyjazz",
  "repository": "...",
  "author": "...",
  "dependencies": [
    "openlilylib/lilyfonts",
    ...
  ],
  "include_files": [
    "lib.ly",
    ...
  ]
}
```

So when installing, lypack should be able to:

- Clone the repository into a temporary directory.
- Read the <code>lypackage.json</code> file.
- Install any dependencies specified in the manifest file.
- Copy the include files from the temporary directory to the correct place under <code>~/.lypack</code>.
- Create a wrapper lilypond script which loads all dependencies, and then loads all files specified in the manifest file as <code>include_files</code>.

#### How lypack will hook into lilypond

Lypack will need to hook into <code>share/lilypond/current/ly/init.ly</code>, inserting the following before the call to <code>\maininput</code> that processes the user's source files:

```lilypond
\include ".lypack/loader.ly"
```

The <code>loader.ly</code> file should define the <code>\loadPackage</code> macro, that should be used to load packages.

#### How different versions of lilypond are managed

Lypack downloads and installs the relevant files for each version of lilypond into a separate directory, e.g. <code>~/lypack/packages/lilypond/2.19.31</code>. Once the files downloaded and copied, lypack creates a wrapper script at <code>~/bin/lilypond</code> (or any appropriate place depending on the OS).

The wrapper script could also invoke a little helper script to automatically select the correct version of lilypond according to the <code>\version</code> in the <code>.ly</code> source file. But maybe this would introduce usability problems, where users would expect the system to run whatever version they set using lypack.

#### Dealing with a pre-existing installation

Lypack should also be able to use the pre-existing installation of lilypond, in a similar fashion to how rvm does this, so:

```bash
lypack use lilypond@system
```

should use the system installed version of lilypond.