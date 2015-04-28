
## Milestones

#### Version 1

- ✔ Tokenization
- ✔ Part-of-Speech tagging
- ✔ Inflector (singularization, pluralization)
- ✔ Acronyms detection
- ✔ Negation detection
- o Profiling (sentiment, politeness, type of sentence)
    + ✔ Token scoring
    + ✔ Scoring consolidation
    + o Politeness
        - o Politeness score
        - o Dirtiness score
    + o Type of sentence
        - ✔ Foreign
        - ✔ Headline
        - ✔ Interrogative
        - ✔ Exclamatory
        - o Imperative
        - o Declarative
        - o Approval
        - o Refusal
- o Date extraction
- o Synonyms manager
- o Tense detection
- o Dependency parsing
- ✔ Example/demo page
- ✔ Entities extraction
    - ✔ Proper nouns
    - ✔ Hashtags
    - ✔ @usernames, 
    - ✔ IPs 
    - ✔ Email address
    - ✔ URL
- o Use a trie for lexicon querying on runtime

#### Version 2

- o Dynamic loading of lexicon, w/ versioning and cache using Application Cache
- o Use from a Web Worker (threaded processing)
