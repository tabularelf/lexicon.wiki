Lexicon currently supports two parsers out of the box. 
However, more can be added with ease thanks to `lexicon_add_language` and `lexicon_add_entry`.

Lexicon supports adding json files automatically via `lexicon_add` and `lexicon_add_async` functions.

### `lexicon_add(filename)`
Parses a json-only file into Lexicon.

**Returns:** `Locale`

### `lexicon_add_async(filename)`
Parses a json-only file into Lexicon, asynchronously.

**Returns:** `Locale`

### `lexicon_async()`
Handles all file asynchronous calls.

**Returns:** `none`

### `lexicon_parse_json`
`lexicon_init(string_or_buffer)`

Returns: `Locale`

Parses a json string/buffer directly into Lexicon.

Example:
```gml
// Parses in a string 
lexicon_parse_json(json_string); 

// Parses a json string
lexicon_parse_json(json_buffer); 
```

### `lexicon_parse_csv`
`lexicon_init(string_or_buffer)`

Returns: `Locale`

Parses a csv string/buffer/grid directly into Lexicon.

Example:
```gml
// Parses a csv string
lexicon_parse_csv(csv_string); 

// Parses a csv buffer
lexicon_parse_csv(csv_buffer, true); 

// Parses a csv grid
lexicon_parse_csv(csv_grid, false); 
```