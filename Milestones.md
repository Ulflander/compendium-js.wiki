### v0.1.0

Planned for august 2015

- [x] Example/demo page
- [x] Lexicon [en]
    - [x] Base lexicon
    - [x] Sentiment lexicon
    - [x] Filter verb inflections when building packed lexicon
- [x] Synonyms handler [multilingual]
- [x] Part-of-Speech tagging [en]
- [x] Noun inflector (singularization, pluralization) [en]
- [x] Verbs inflector + lexicons [en]
    - [x] Regular verbs
    - [x] Irregular verbs
- [x] Acronyms detection [multilingual]
- [x] Negation detection [multilingual]
- [x] Entities extraction [multilingual]
    - [x] Proper nouns
    - [x] Hashtags
    - [x] @usernames, 
    - [x] IPs 
    - [x] Email address
    - [x] URL
- [ ] Dependency parsing [en]
    - [x] Basic parsing (engine running, few tests)
    - [ ] Reliable parsing (engine reliable ~50 tests minimum)
- [ ] Profiling (sentiment, politeness, type of sentence) 
    + [x] Token scoring [multilingual]
    + [x] Scoring consolidation [multilingual]
    + [x] Politeness [multilingual]
        - [x] Politeness score
        - [x] Dirtiness score
    + [x] Basic tense detection [multilingual]
        - [x] Verb based
        - [ ] Modal based
    + [ ] Type of sentence [en]
        - [x] Foreign
        - [x] Headline
        - [x] Interrogative
        - [x] Exclamatory
        - [x] Imperative
        - [ ] Declarative
        - [x] Approval
        - [x] Refusal

### v0.2.0

Planned for october 2015

- [ ] Full API documentation
- [ ] Date extraction [en]
- [ ] Lexicon [fr]
    - [ ] Base lexicon
    - [ ] Sentiment lexicon
- [ ] Verbs inflector + lexicons [fr]
    - [ ] Regular verbs
    - [ ] Irregular verbs
- [ ] Part-of-Speech tagging [fr]
- [ ] Noun inflector (singularization, pluralization) [fr]
- [ ] Lexer
    - [ ] Merge sentences that only contain emoticons with the previous sentence
- [ ] Profiling 
    + [ ] Type of sentence [fr]
        - [ ] Foreign
        - [ ] Headline
        - [ ] Interrogative
        - [ ] Exclamatory
        - [ ] Imperative
        - [ ] Declarative
        - [ ] Approval
        - [ ] Refusal
- [ ] Advanced dependency parsing (150+ tests) [en]
- [ ] Basic dependency parsing (50+ tests) [fr]

### v0.3.0

Planned for november 2015

- [ ] Advanced dependency parsing (150+ tests) [fr]

### v1.0.0

Planned for december 2015

- [ ] Documentation build & update process
- [ ] Hosting on JsDelivr CDN
- [ ] Use a trie for lexicon querying on runtime

### v2.0

- [ ] Dynamic loading of lexicon, w/ versioning and cache using Application Cache
- [ ] Use from a Web Worker (threaded processing)
