## Lypack - the Lilypond Package Manager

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

# installing dependencies from file
lypack resolve myfile.ly
```

Including packages in a lilypond file:

```lilypond
\require "openlilylib/lilyjazz" % github repository, implicitly
\require "github.com/openlilylib/scholarly@0.2" % github repository, specific version
```

The <code>resolve</code> command is used to automatically install the correct lilypond version and all required packages by parsing the lilypond file, intercepting all <\resolve> commands and the lilypond <code>\version</code>, make sure the right versions of lilypond and all packages are installed, then invoke the right version of lilypond:

```bash
lypack compile test.ly
```

#### Developer interface

The package repository should include a <code>package.ly</code> file. That file will in turn will be loaded by lypack whenever the user looks for it. Of course, this file can include other files in the same repository.

Fonts to be installed should be placed in a <code>fonts</code> directory. More fonts functionality to be discussed further in the future.

So when installing, lypack should:

- Clone the repository into a temporary directory.
- Parse the package's files (see below), parse any <code>\require</code> calls, and install the required dependencies (recursively).
- Copy the package files into <code>~/.lypack/packages/&lt;package-name&gt;@&lt;version@gt;</code>

For details on package loading see below.

#### How lypack will hook into lilypond

1.  ~~Hook on init:~~

~~Lypack will need to hook into <code>share/lilypond/current/ly/init.ly</code>, inserting the following before the call to <code>\maininput</code> that processes the user's source files:~~

```lilypond
\include ".lypack/loader.ly"
```

~~The <code>loader.ly</code> file should define the <code>\require</code> command, which loads a package.~~

2. Include from wrapper

If we're using a wrapper anyway (i.e. to invoke Lilypond), this technique should be preferred because a) we don't need to modify any lilypond installation file; and b) we can create a custom loader file that contains a map of all package versions to be loaded by \require.

Lypack creates a temporary wrapper that defines the dependencies and the <code>\require</code> command, then includes the user's file.

#### How packages are loaded

The lilypond wrapper script performs the following action:

- Parse the command line arguments.
- The specified input file is searched for a <code>\version</code> specifier. If one is found, it is used by the wrapper script to determine which version of lilypond to use. (See section below on selection of lilypond version).
- The specified input file is searched for calls to <code>\require</code> specifier. Any found instances are added to a list of requested dependencies, both the package name and the version specifier.
- Any <code>\include</code>d files are also processed as above (recursively).
- The dependency graph is computed - any package required by the user is also parsed for any dependencies. Once the system resolves the version used for each package, it creates a temporary file that includes both the definition of <code>\require</code> in Scheme, and a Scheme hash table containing a mapping of _requested package with version spec_ to _actual path for package_. So well have something like:

```scheme
#(begin
  (define package-refs (make-hash-table))
  (hash-set! package-refs "lilyjazz@>=0.3" "/Users/sharon/.lypack/packages/lilyjazz@0.4.1")
  (hash-set! package-refs "lilyjazz@>~>0.4" "/Users/sharon/.lypack/packages/lilyjazz@0.4.1")
)

require = #(define-void-function (parser location package)(string?)
  (let* 
    (
      (path (hash-ref package-refs package))
    )
    (if #t (begin
      #{ \include #path #}
    ))
  )
)

```

#### How versions are resolved

Resolving the correct version to use for each dependency can become quite a complex affair, especially once transitive dependencies exist and multiple versions of each package are installed on the user's machine. For the proof of concept we use a naive algorithm that works as follows:

- For each dependency, select all available versions that conform to the version specifier. Do this recursively for transitive dependencies.
- Create all possible combinations of package versions in the dependency tree.
- Remove all combinations where there is a version mismatch for any of the packages.
- Sort the valid combinations by version (with precedence for the primary packages - the packages the user asked for).

[An implementation](https://gist.github.com/ciconia/b151c8e54c775a78562b)

#### How different versions of lilypond are managed

Lypack downloads and installs the relevant files for each version of lilypond into a separate directory, e.g. <code>~/lypack/packages/lilypond/2.19.31</code>. Once the files downloaded and copied, lypack creates a wrapper script at <code>~/bin/lilypond</code> (or any appropriate place depending on the OS).

The wrapper script could also invoke a little helper script to automatically select the correct version of lilypond according to the <code>\version</code> in the <code>.ly</code> source file. But maybe this would introduce usability problems, where users would expect the system to run whatever version they set using lypack.

#### Dealing with a pre-existing installation

Lypack should also be able to use the pre-existing installation of lilypond, in a similar fashion to how rvm does this, so:

```bash
lypack use lilypond@system
```

should use the system installed version of lilypond.