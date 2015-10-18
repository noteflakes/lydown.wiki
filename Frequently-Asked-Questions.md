#### Why lydown? Why not just use plain lilypond?

Lilypond is a great tool. It offers a very good engraving (read: usually much better than commercial products) quality, it's free, and the fact that it's a text-based, rather than a WYSIWYG, tool, brings with it [all sorts of benefits](http://lilypondblog.org/2013/07/plain-text-files-in-music/), such as documentation using comments, version control, flexibility in moving between computing platforms and longevity of the source data.

However, lilypond also has some drawbacks, among which: a relatively verbose syntax with a "programming language" feel that can be off-putting for non-hacker musicians; it's kinda slow, so the edit-compile-verify editing cycle can be frustrating; lilypond lacks features such as automatic part extraction, easy generation of MIDI files, and vertical editing. Lilypond is also missing a good way to integrate with software such as editors and conversion tools. For example, currently there's no way to extract the layout information from lilypond, and there's no easy way to tell it to layout only a range of measures.

Lydown provides a solution to some of these problems, and attempts to make the process of engraving music much more efficient and pleasant. Lydown is geared towards writing both [short snippets](https://github.com/ciconia/lydown#hello-world-in-lydown) and [large-scale works](https://github.com/ciconia/music/tree/master/bach/BWV247). It offers easy part-extraction, easy generation of MIDI and even MP3 files, and an efficient proofing mode which significantly speeds up the edit-compile-verify cycle, showing the user only the parts and the measures that were changed.

#### Why does lydown use a different syntax from that of lilypond?

The lilypond syntax is very expressive and quite complex, and it allows the engraving of very complex music. But in my experience, it also has some weaknesses, among which:

- It exhibits a programmer's mindset, with variables, nested structures, and even scheme functions that 
  can be used to extend functionality. This might not be very intuitive for musicians or musicologists who 
  are not programmers. Personally, I'd rather not think in terms of nested braces and variables, and 
  Scheme code gives me a headache :-).
- Whitespace between notes is obligatory. Having edited about 80 substantial musical works using lilypond 
  syntax, I have found having to hit the space key hundreds of times per page to be a pain in the thumb 
  and a significant slowdown.
- Lilypond has no way to enter repeated rhythmic patterns. When editing baroque music, with its frequent 
  use of sequences and ostinato patterns, having to write <code>c8 d16 e d8 e16 f e8 f16 g</code> sucks.

So the lydown syntax was designed to be a descriptive, rather than imperative, way to write music. In fact, the inspiration for it came for [organ tablature](https://en.wikipedia.org/wiki/Organ_tablature), which was a way to notate music used from the late middle ages up until the 18th century. In organ tablature, pitches are notated as letters, and durations are notated separately, above the pitches, and there are no staves.

So in lydown, what you see is no curly braces, no boilerplate, simply music:

```lydown
4c'8defgab 1c
```

The lydown syntax prefers the most concise form of notation, so whitespace between notes is (usually) optional, [accidentals](http://ciconia.github.io/lydown/#accidentals) are needed only when deviating from the key signature, and there's a super efficient way to notate [repeating rhythmic patterns](http://ciconia.github.io/lydown/#repeated-articulation-and-rhythmic-patterns-macros).

#### Are there any downsides to using lydown over lilypond?

Yes. Lydown will never be as flexible as lilypond. You can't embed scheme functions in lydown, and anyway lydown hides a lot of implementation details that make it harder to override or extend lilypond's default behaviour. Instead, lydown was designed to meet the needs of most users, and to provide the features needed for 90% of use cases.

So some features needed certain users might not be available in lydown (especially considering that it is still a very young project). For example, lydown currently has no support for hairpin dynamics, tablature, or percussion notation. Lydown currently provides no way to control layout. Users who need these features now are better off staying with plain lilypond.

#### Why does the duration value come before the note name?

In lilypond, the duration value comes after the note to which it applies, but it remains valid until it is changed. So you can say that the duration behaves like a mode, but the mode is specified only after the first note to which it applies, which to me personally seems counter intuitive:

```lilypond
c4 d8 e f2
```

So in lydown, the duration comes before the note to which it applies:

```lydown
4c 8d e 2f
```

Which to my eyes reads much better. There's also another benefit of placing the duration before the note, and it is the use of macros:

```lydown
{8_16__} cde def efg 4f
```

#### Why does lydown use pitches and accidentals relative to the key signature?

There numerous advantages to using diatonic pitches (instead of chromatic): first of all, it is much faster to write:
