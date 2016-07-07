The next step for lydown is turning it from a kit for putting together scores of moderate complexity, into a complete, integrated, interactive music typesetting environment. The following issues need to be addressed:

- Parsing and compilation speed, and especially getting the most out of lilypond.
- Providing good tools and interfaces for tweaking scores (including determining page breaks).
- Providing a good abstraction of score structure which also deals with global definitions, and goes beyond simple tree file structure.
- Later - providing tools and syntax for preparing scores for keyboard instruments, as well as modern scores (i.e. anything after 1750).

For that end, lydown should be turned from a command-line program into an interactive application which includes an editor and a few other UI elements, and which completely abstracts away the compilation of scores and the generation of lilypond code.

The application will use a lilypond slave process to manage generated lilypond code and compile it on demand according to the rules set by the user. This technique is used in order to maximise lilypond performance both for generating previews ("proofs") of currently edited music, and for simultaneous compilation of different "editions" such as scores and extracted parts.

The application will abstract away the notion of files by providing two kinds of content units: stream and layout. A stream represents a sequence of musical events - usually a contiguous musical part. A layout represents a specific rendering of a complete musical work - which may include multiple movements and multiple parts in each movement.

The application will provide tools for editing streams and layouts, mostly in text form, and will provide several enhancements for a better editing experience:

- The stream editor will include a preview pane that shows a snippet of the music currently under the cursor. The preview pane will be updated anytime the cursor is moved or the music under the cursor is changed. Preview controls: number of measures before and after the current location (default: 1), whether to include styling info, and selection of a layout to apply to the proof.
- When multiple streams (of the same movement) are open for editing, the cursor positions in all of them are synchronised so as to always point to the same musical moment.

## Tweaks

\\ specifying moments in lydown syntax
\key:C
@4 \key:D

\\ bar numbers
@4

\\ moment in bar
@4:1/4 \\ 1/4 after beginning of bar

\\ moment in bar
@2:+4 \\ 1/4 after beginning of bar
@3:+4+8 \\ 3/8 after beginning of bar



\\ tweaks
- global
@2:+4 \s:2:0:0:2
@15 \pageBreak
- flute
@2:+4 \s:2:0:0:2

\\ File structure

    01-sinfonia
      global.ld
      oboe.ld
      violino1.ld
      ...
    ...
    _layouts
      chorton
        score.ld
        violino1.ld
        ...
      kammerton
        score.ld
        ...
