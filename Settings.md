Lexicon includes a couple settings located under `lexicon_settings`.

### General
## LEXICON_DEBUG_WARNINGS
| Default Option| Purpose|
| ------------- | ------------- |
| false| Toggles whether debug messages will be printed to the console or not. |

## LEXICON_USE_CACHE
| Default Option| Purpose|
| ------------- | ------------- |
| true| Toggles whether the cache is used at all. |

## LEXICON_USE_ADVANCE_CACHE
| Default Option| Purpose|
| ------------- | ------------- |
| true| Toggles whether the advance cache is used, spending some extra time to support text pointers with rapid changing elements.|

## LEXICON_AUTO_GC_CACHE
| Default Option| Purpose|
| ------------- | ------------- |
| true| Toggles whether the cache system auto clears. |

## LEXICON_CACHE_TIMEOUT
| Default Option| Purpose|
| ------------- | ------------- |
| 4000| Determines how long the cache system should keep an unused entry (in milliseconds) before it is removed. |

## LEXICON_CACHE_THRESHOLD
| Default Option| Purpose|
| ------------- | ------------- |
| 2| Determines how many strings must it replace before it registers in the cache system. |

## LEXICON_GC_NEXT_TICK
| Default Option| Purpose|
| ------------- | ------------- |
| 60| Mostly to prevent the cache system from running the garbage collector every frame, and instead once per second.|