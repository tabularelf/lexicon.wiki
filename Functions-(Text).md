### `lexicon_text`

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
lexicon_text("text.introduction1");

// Returns the specific string/pointer. Replacing a single entry with `%s`.
lexicon_text("text.introduction1", current_time/1000);

// Returns the specific string/pointer. Replacing two+ single entry with `%s`.
lexicon_text("text.introduction1", current_time/1000, "This was added in");
```

### `lexicon_text_array`

The same as `lexicon_text`, but takes in an array for multiple replace characters.

Returns: `string` or `text pointer`

```gml
// Returns the specific string/pointer with array entries replacing the replace character.
var _array = [current_time/1000, fps, fps_real];
lexicon_text("text.introduction1", array);
```

### `lexicon_text_struct`

A special variation of `lexicon_text`, that uses a struct. It doesn't use the replace characters, but rather follows a very unique format. 
New to v1.1.0 of Lexicon. All replace characters are instead variable names. i.e. `{{variable_name}}`

Returns: `string` or `text pointer`

```gml
// Returns the specific string/pointer, with struct modifiers
var _struct = {playerName: "TabulerElf"};
lexicon_text_struct("text.introduction1", _struct);
```