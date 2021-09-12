
### `lexicon_entry_add(text_pointer, string)`

This will add a new text entry to an existing language.

Example:
```gml
lexicon_add_entry("en-US, "text.test", "This is a test %s.");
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