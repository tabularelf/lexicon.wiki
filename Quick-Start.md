# How do I setup Lexicon?

Once added to your project, Lexicon will automatically initialise its core functionality when you run the game.
Lexicon requires your language files to be in either JSON or CSV format. 

The format of these files are as follows:

JSON:
```json
{
	"language": "Languge Name",
	"locale": "locale",
	"text": {
		"text.pointer": "TextA",
		"text.pointer2": "TextB",
	}
}
```
Or
```json
{
	"language": "Languge Name",
	"locale": ["Locale A", "Locale B"],
	"text": {
		"text.pointer": "TextA",
		"text.pointer2": "TextB",
	}
}
```

CSV:
|Language|Languge Name|Language Name 2|
|------|------|------|
|Locale|Locale A| ["Locale B", "Locale C"]
|text.pointer|TextA|TextB
|text.pointer2|TextC|TextD

Lexicon will assign all locales in an array to the same Language Name. 

Note: Lexicon refers "text pointers" as the text entry name.

Once you have your language file/s, you only need to setup this snippet of code here.

```gml
// To declare a language
// i.e. lexicon_index_declare("English", "en-US");
lexicon_index_declare(Language Name, Locale);

// To add JSON
// i.e. lexicon_index_add_json("en-US", "english.json")
// i.e. lexicon_index_add_json("English", "english.json")
lexicon_index_add_json(Language Name/Locale, language.json);

// To add CSV
// i.e. lexicon_index_add_csv("en-US", "locale.csv");
// i.e. lexicon_index_add_csv("English", "locale.csv");
lexicon_index_add_csv(Language Name/Locale, myLanguages.csv);

// Set Language
lexicon_language_set(Language Name);
```

A note on CSV files: CSV files **don't** add all languages to Lexicon. The languages/locales are used to help Lexicon verify what language it's searching for. If you plan on using CSV files, please add them to each language you are planning to choose. This is an option I'm willing to look into, but it's uncertain if and when I'll make that happen.

If you prefer to use the definitions file (See https://github.com/tabularelf/lexicon/wiki/Definitions-Format)

```gml
lexicon_index_definitions("definitions.json");

// Set Language
lexicon_language_set(Language Name);
```

As for fetching text, you just need to do.
```gml
// For fetching text
// i.e. lexicon_text("game_intro_text");
var _text = lexicon_text("text.pointer");
```