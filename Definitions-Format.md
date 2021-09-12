(See https://github.com/tabularelf/lexicon/wiki/Functions-(General)#lexicon_index_definitions for what this page is for.)

### Format
| Arguments| Datatype| Purpose |
| ------------- | ------------- |------------- |
| language | string| The language name.
| locale| string/array| The locale Lexicon will assign it to. If it's an array, Lexicon will assign multiple locales to the language.
| file/files | string/struct/array| Tells Lexicon what file/s to look for. As well as storing any additional arguments.
| [fallbackLocale] | string| Assigns a fallbackLocale to the language, based via the locale defined. If the locale is an array, Lexicon will use the first locale presented within the array.

Often at times you want to allow your community or anyone on your team to add new translations. Whether it's for modding, DLC or some other purpose.

The definitions format is nothing super special. As it's based upon JSON. However, it's designed in a way to be both simple while offering advanced functionality.

```json
{
	"English": {
		"locale": "en-US",
		"file": "english.json"
	}
}
```

This is the bare minimum for a language index entry for the definitions format. Of course, it accepts more than one entry.

```json
{
	"English": {
		"locale": "en-US",
		"file": "english.json"
	},
	"French": {
		"locale": "fr-FR",
		"file": "french.json"
	}
}
```

This of course, also allows csv loading.

```json
{
	"English": {
		"locale": "en-US",
		"file": "locale.csv"
	},
	"French": {
		"locale": "fr-FR",
		"file": "locale.csv"
	}
}
```

But what if, you wanted more than one file to load, or have some special arguments needed. Say, asynchronous loading for example? Or defining the fallbackLocale? Or loading in multiple files? The definitions format also allows you to define that and more by doing:

```json
{
	"English": {
		"locale": "en-US",
		"fallbackLocale": "en",
		"files": [{
			"filePath": "locale.csv",
			"fileType": "csv",
			"isAsync": true,
			"arguments": [";", "'"]
		}, 
		{
			"filePath": "english.json",
			"fileType": "json",
			"isAsync": true
		}]
	}
}
```

In short, there's multiple ways to handle cases. The `fileType` argument is for situations where your file is a CSV/JSON format, but the filename extension is different. (Not having `.json` or `.csv`)