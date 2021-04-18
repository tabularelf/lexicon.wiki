### lexicon_text

The bread and butter of the main system. Takes a text pointer (a string), such as `text.introduction1`, `text_introduction1`, `textIntroduction1` or any kind of flavour. So long as it's a string, it works.

Returns: `string` or `text pointer`

The additional optional arguments replace `%s` with each and every subsequent argument. i.e.

This: 
`This is a test string that contains %s million!`

To:
`This is a test string that contains 100 million!`

Example:
```gml
// Returns the specific string/pointer
lexicon_text("text.introduction1`);

// Returns the specific string/pointer. Replacing a single entry with `%s`.
lexicon_text("text.introduction1`, current_time/1000);

// Returns the specific string/pointer. Replacing two+ single entry with `%s`.
lexicon_text("text.introduction1`, current_time/1000, "This was added in");
```