### lexicon_init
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

### lexicon_text

The bread and butter of the main system. Takes a text pointer (a string), such as `text.introduction1`, `text_introduction1`, `textIntroduction1` or any kind of flavour. So long as it's a string, it works.
Returns either the text pointer or the string from the set localization.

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

### lexicon_set_replace_chr

This will set the replace character (default: `%s`) to whatever you desire.

Example:
```gml
// This will set the replace character to "$t"
lexicon_set_replace_chr("$t");
```

### lexicon_get_replace_chr

This will get the replace character (default: `%s`).

Example:
```gml
// This will return the replace character.
var _chr = lexicon_get_replace_chr();
```

### lexicon_add_entry

This will add a new text entry to an existing language.

Example:
```gml
lexicon_add_entry("en-US, "text.test", "This is a test %s.");
```

### lexicon_remove_entry
This will remove a text entry from an existing language.

Example:
```gml
lexicon_remove_entry("en-US, "text.test");
```

### lexicon_add_language(language, locale)
This will add a new language entry to Lexicon.

Example:
```gml
lexicon_add_language("English", "en-US");
```

### lexicon_remove_language(locale)
This will remove a language entry from Lexicon.

Example:
```gml
lexicon_remove_language("en-US");
```

### lexicon_exists_language(language)
This will check to see if a specific language exists.

Example:
```gml
lexicon_exists_language("English");
```

### lexicon_exists_locale(locale)
This will check to see if a specific locale exists.

Example:
```gml
lexicon_exists_locale("en-US");
```
