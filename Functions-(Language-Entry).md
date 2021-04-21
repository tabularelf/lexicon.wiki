
### `lexicon_add_entry(locale, text_pointer)`

This will add a new text entry to an existing language.

Example:
```gml
lexicon_add_entry("en-US, "text.test", "This is a test %s.");
```

### `lexicon_remove_entry(locale, text_pointer)`
This will remove a text entry from an existing language.

Example:
```gml
lexicon_remove_entry("en-US, "text.test");
```

### `lexicon_add_language(language, locale)`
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