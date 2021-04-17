Lexicon currently supports two parsers out of the box. 
However, more can be added with ease thanks to `lexicon_add_language` and `lexicon_add_entry`.

### lexicon_parse_json
`lexicon_init(string_or_buffer)`

Parses a json string/buffer directly into Lexicon.

Example:
```gml
// Initalizes & sets the default locale to the OSes settings. And replace character to %s
lexicon_parse_json(json_string); 

// Initalizes & sets the default locale to "en-US". And replace character to %s.
lexicon_init(json_buffer); 
```