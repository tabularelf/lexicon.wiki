
### `lexicon_entry_add`
| Arguments| Datatype| Purpose |
| ------------- | ------------- |------------- |
| text_pointer| string| Name of text pointer
| string| string| The string you want the text pointer to return.

This will add a new text entry to an existing language.

Note: This is really meant for Lexicons own internal purposes. And therefore isn't strictly supported.

Example:
```gml
// Adds a string that supports replacement characters.
lexicon_add_entry("text.test", "This is a test %s.");

// Adds a string that supports {{variable}} names.
lexicon_entry_add("text.test2", "This is a test {{myTest}}.");
```

### `lexicon_language_exists`
| Arguments| Datatype| Purpose |
| ------------- | ------------- |------------- |
| language| string| The language you want to check.

This will check to see if a specific language exists.

Example:
```gml
// Checks to see if "English" is a valid entry, and then sets it to "English".
if (lexicon_language_exists("English")) {
	lexicon_language_set("English");
}
```

### `lexicon_locale_exists`
| Arguments| Datatype| Purpose |
| ------------- | ------------- |------------- |
| locale| string| The locale you want to check.

This will check to see if a specific locale exists.

Example:
```gml
// Checks to see if "en-US" is a valid entry, and then sets it to "en-US".
if (lexicon_locale_exists("en-US")) {
	lexicon_locale_set("en-US");
}
```

### `lexicon_locale_get`
| Arguments| Datatype| Purpose |
| ------------- | ------------- |------------- |
| None| | 

This will check to see if a specific locale exists.

Example:
```gml
// Stores the locale in the temporary variable _locale
var _locale = lexicon_locale_get();
```

### `lexicon_locale_set`
| Arguments| Datatype| Purpose |
| ------------- | ------------- |------------- |
| locale| string| The locale you want set.
| [force_flush]| boolean| (Default True): Flushes the text pointer cache.

This will change the locale (and language) to either an existing locale or `unknown` if a fallback couldn't be found.

Example:
```gml
// Sets "en-US" to the locale.
lexicon_locale_set("en-US");
```

### `lexicon_language_get`
| Arguments| Datatype| Purpose |
| ------------- | ------------- |------------- |
| None| | 

This will check to see if a specific language exists.

Example:
```gml
// Stores the language name in the temporary variable _language 
var _language = lexicon_language_get();
```

### `lexicon_language_set`
| Arguments| Datatype| Purpose |
| ------------- | ------------- |------------- |
| locale| string| The locale you want set.
| [force_flush]| boolean| (Default True): Flushes the text pointer cache.

This will change the English (and locale) to either an existing language or `unknown` if a fallback couldn't be found.

Example:
```gml
// Sets "English" to the locale.
lexicon_language_set("English");
```

### `lexicon_languages_get_array`
| Arguments| Datatype| Purpose |
| ------------- | ------------- |------------- |
| locale| string| The locale you want set.
| None| |

This will get all of the locales/languages in a 2D array stored as:

```
[0][0] = language;
[0][1] = locale;
```

Example:
```gml
// Stores the locales/languages in a temporary variable, loops and draws all of the locales/languages on screen.
var _array = lexicon_languages_get_array();
var _size = array_length(_array);
var _i = 0;
repeat(_size) {
	draw_text(32,32 + (32*_i), _array[0]);
	++_i;
}
```