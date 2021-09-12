### `lexicon_index_declare`
`lexicon_index_declare(language, locale. [fallbackLocale])`

This declares a new index entry to Lexicon. Lexicon will use these entries to switch and keep track of file/s for that one language/locale.

Example:
```gml
// Initalizes & sets the default locale to "en-US". And replace character to %s.
lexicon_index_declare("English", "en-US"); 

// Initalizes & sets the default locale to "en-US". And replace character to "$t".
lexicon_index_declare("English", "en-US", "en"); 
```

### `lexicon_set_replace_chr`

This will set the replace character (default: `%s`) to whatever you desire.

Example:
```gml
// This will set the replace character to "$t"
lexicon_set_replace_chr("$t");
```

### `lexicon_get_replace_chr`

This will get the replace character (default: `%s`).

Example:
```gml
// This will return the replace character.
var _chr = lexicon_get_replace_chr();
```

### `lexicon_flush_cache`

This will flush Lexicon's internal cache system.

Example:
```gml
lexicon_flush_cache();
```