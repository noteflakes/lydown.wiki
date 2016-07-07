The next step for lydown is turning it from a kit for putting together scores of moderate complexity, into a complete, integrated, interactive music typesetting environment. The following issues need to be addressed:

- Parsing and compilation speed, and especially getting the most out of lilypond.
- Providing good tools and interfaces for tweaking scores (including determining page breaks).
- Providing a good abstraction of score structure which also deals with global definitions, and goes beyond simple tree file structure.
- Later - providing tools and syntax for preparing scores for keyboard instruments, as well as modern scores (i.e. anything after 1750).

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
