
### 0.0.7

- Better sentiment profiling for mixed sentiment, in particular when using multiple adverbs
- Politeness, dirtiness scores
- Synonyms feature for tokens normalization
    - Used by PoS tagger in case no other method returned a tag

### 0.0.6

- Add `interrogative` and `exclamatory` sentence types
- Fix low confidence for obvious PoS tagging (CD, SYM...)
- [Gulpfile] Add test run on live rebuild

### 0.0.5

- Statistics skips punctuation tokens
- Improve verb inflector
- Better sentiment profiling
- Better breakpoint detection
