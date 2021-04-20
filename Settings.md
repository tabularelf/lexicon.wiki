Lexicon includes a couple settings located under `lexicon_settings`.

### General
## LEXICON_DEBUG_WARNINGS
| Default Option| Purpose|
| ------------- | ------------- |
| false  | Toggles whether debug messages will be printed to the console or not. |

## LEXICON_USE_CACHE
| Default Option| Purpose|
| ------------- | ------------- |
| true| Toggles whether the cache is used. Turning it off may have some performance drops if doing a lot of string replacing. |

## LEXICON_USE_ADVANCE_CACHE
| Default Option| Purpose|
| ------------- | ------------- |
| true| Toggles whether the advance cache is used, spending some extra time to support text pointers with rapid changing elements. Turn this off only if you don't replace much strings |

## LEXICON_USE_ADVANCE_CACHE
| Default Option| Purpose|
| ------------- | ------------- |
| true| Toggles whether the advance cache is used, spending some extra time to support various different text pointers. Turn this off only if your strings don't change as much. |

## LEXICON_CACHE_TIMEOUT
| Default Option| Purpose|
| ------------- | ------------- |
| 4000| Determines how long the cache system should keep an unused entry (in milliseconds) before it is removed. |

## LEXICON_CACHE_THRESHOLD
| Default Option| Purpose|
| ------------- | ------------- |
| 2| Determines how many strings must it replace before it caches it. Note: This only applies to `lexicon_text` and `lexicon_text_array`. `lexicon_struct` always gets cached. |

## LEXICON_GC_NEXT_TICK
| Default Option| Purpose|
| ------------- | ------------- |
| 60| Mostly to prevent the cache system from running the garbage collector every frame, and instead once per second.|