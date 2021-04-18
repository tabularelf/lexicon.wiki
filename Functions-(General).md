### `lexicon_init`
`lexicon_init([default_locale], [default_replace_chr])`

Initalizes Lexicon system. Optionally allows to set the default locale, as well as the default replace character.
Leaving it as `lexicon_init()` will use the OSes default language (as `os_get_language() + "-" + os_get_region()`)and the default replace character will be set as `%s`.

Example:
```gml
// Initalizes & sets the default locale to the OSes settings. And replace character to %s
lexicon_init(); 

// Initalizes & sets the default locale to "en-US". And replace character to %s.
lexicon_init("en-US"); 

// Initalizes & sets the default locale to "en-US". And replace character to "$t".
lexicon_init("en-US", "$t"); 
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