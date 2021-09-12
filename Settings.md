Lexicon includes a couple settings located under `lexicon_settings`.

### General
## LEXICON_USE_FIRST_ENTRY_ADDED
| Default Option| Purpose|
| ------------- | ------------- |
| false| Uses the first entry added automatically. |

Basically when you use `lexicon_index_declare` or `lexicon_index_defitionins`, it'll use whatever language is specified first.

## LEXICON_DEBUG_WARNINGS
| Default Option| Purpose|
| ------------- | ------------- |
| false| Toggles whether debug messages will be printed to the console or not. |

This is only used for debugging purposes. 

## LEXICON_USE_CACHE
| Default Option| Purpose|
| ------------- | ------------- |
| true| Toggles whether the cache is used at all. |

Turning this off will cause a drop in performance, if you do a lot of string replacements.

## LEXICON_USE_ADVANCE_CACHE
| Default Option| Purpose|
| ------------- | ------------- |
| true| Toggles whether the cache system spends some extra processing to support rapid changing elements.|

You may turn this off if you don't really replace strings as much. Otherwise, turning it off with rapid changing elements will cause Lexicon to not update.

## LEXICON_AUTO_GC_CACHE
| Default Option| Purpose|
| ------------- | ------------- |
| true| Toggles whether the cache system auto clears. |

Only disable this if you're handling the cache manually via `lexicon_flush_cache()` or the internal function `__lexicon_handle_cache()`

## LEXICON_CACHE_TIMEOUT
| Default Option| Purpose|
| ------------- | ------------- |
| 4000| Determines how long the cache system should keep an unused entry (in milliseconds) before it is removed. |

This applies to all entries of `lexicon_text`, `lexicon_array` and `lexicon_text_struct`

## LEXICON_CACHE_THRESHOLD
| Default Option| Purpose|
| ------------- | ------------- |
| 2| Determines how many strings must it replace before it registers in the cache system. |

Note: This only applies to `lexicon_text` and `lexicon_text_array`. `lexicon_struct` always gets cached, no matter what.

## LEXICON_GC_NEXT_TICK
| Default Option| Purpose|
| ------------- | ------------- |
| 60| How many frames before it processes the garbage collector. Currently once per second.|

This was put in place to make sure the cache system doesn't repeatedly run the garbage collector every time `lexicon_text`, `lexicon_text_array` or `lexicon_text_struct` is called.