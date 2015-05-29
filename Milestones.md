### v0.1.0

- [ ] Lexicon
    - [x] Base lexicon
    - [x] Sentiment lexicon
    - [ ] Filter verb inflections when building packed lexicon
- [x] Synonyms handler
- [x] Part-of-Speech tagging
- [x] Noun inflector (singularization, pluralization)
- [x] Verbs inflector + lexicons
    - [x] Regular verbs
    - [x] Irregular verbs
- [x] Acronyms detection
- [x] Negation detection
- [x] Example/demo page
- [x] Entities extraction
    - [x] Proper nouns
    - [x] Hashtags
    - [x] @usernames, 
    - [x] IPs 
    - [x] Email address
    - [x] URL
- [ ] Dependency parsing
    - [x] Basic parsing (engine running, few tests)
    - [ ] Reliable parsing (engine reliable ~50 tests minimum)
- [ ] Profiling (sentiment, politeness, type of sentence)
    + [x] Token scoring
    + [x] Scoring consolidation
    + [x] Politeness
        - [x] Politeness score
        - [x] Dirtiness score
    + [x] Basic tense detection
        - [x] Verb based
        - [ ] Modal based
    + [ ] Type of sentence
        - [x] Foreign
        - [x] Headline
        - [x] Interrogative
        - [x] Exclamatory
        - [x] Imperative
        - [ ] Declarative
        - [x] Approval
        - [x] Refusal

### v0.2.0

- [ ] Lexer
    - [ ] Merge sentences that only contain emoticons with the previous sentence
- [ ] Advanced dependency parsing (150+ tests)
- [ ] Date extraction
- [ ] Documentation build & update process
- [ ] Hosting on JsDelivr CDN

### v0.3.0

- [ ] Full API documentation

### v1.0.0

- [ ] Use a trie for lexicon querying on runtime

### v2.0

- [ ] Dynamic loading of lexicon, w/ versioning and cache using Application Cache
- [ ] Use from a Web Worker (threaded processing)
