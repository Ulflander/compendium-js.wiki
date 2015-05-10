
Summary:

- [Analysis process](#analysis-process)
    1. [Decoding](#decoding)
    2. [Lexer](#lexer)
    3. [Cleaner](#cleaner)
    4. [Part-of-speech tagging](#part-of-speech-tagging)
    5. [Dependency parsing](#dependency-parsing)
    5. [Detectors](#detectors)
- [Lexicons](#lexicons)

## Analysis process

#### Decoding

Handles decoding of HTML entities (e.g. `&amp;` to `&`), and normalization of some abbreviations that involve breakpoints chars (e.g. `w/` to `with`).

#### Lexer

No good part-of-speech tagging is possible without a good [lexer](http://en.wikipedia.org/wiki/Lexical_analysis). A lot of efforts has been put into the Compendium's lexer, so it provides the right tokens to be analysed. Currently the lexer is a combination of four passes:

- A first pass splits the text into sentences
- A second one applies some regular expressions to extract specific parts of the sentences (URLs, emails, emoticons...)
- The third pass is a char by char parser that splits tokens in a sentence, relying on [Punycode.js](https://github.com/bestiejs/punycode.js/) to properly handle emojis
- The final pass consolidates tokens like acronyms, abbreviations, contractions..., and handles a few exceptions

#### Cleaner

This very little piece runs after the lexer, and is in charge to normalize a few other slangs (e.g. `gr8` to `great`).

#### Part-of-speech tagging

Tagging is performed using a [Brill tagger](http://en.wikipedia.org/wiki/Eric_Brill) (i.e. a base lexicon and some set of rules), with the addition of some inflection-based rules.

It's been inspired by the following projects that are worth being checked out:
- Eric Brill tagger: latest implementation published under MIT license is available for download on Plymouth University [at this link (direct download)](http://www.tech.plym.ac.uk/soc/staff/guidbugm/software/RULE_BASED_TAGGER_V.1.14.tar.Z).
- [Mark Watson's FastTag Java library](https://github.com/mark-watson/fasttag_v2), one of the implementation of Brill's tagger.
- [NLP Compromise](https://github.com/spencermountain/nlp_compromise), another great JS NLP toolkit, with an interesting inflection-based approach

PoS tagging tests are performed both against the [Penn Treebank](http://www.cis.upenn.edu/~treebank/) dataset, to get a global metric of Compendium's PoS tagging efficiency, and against a set of tests generated with the [Stanford PoS tagger](http://nlp.stanford.edu/software/tagger.shtml), double checked with common sense and [another](http://nlpdotnet.com/services/Tagger.aspx) machine-learning oriented tagger.

#### Dependency parsing

Dependency parsing module. Still experimental, and requires a lot of additional rules, but promising.

Inspired in some extent by Syntex from Didier Bourigault [ref. (fr)](http://slideplayer.fr/slide/1150457/).

Constraint based. Constraints are:

- The governor is the head of the sentence (it doesnt have a master)
- When possible, the governor is the first conjugated verb of the sentence
- All other tokens must have a master
- A token can have one and only one master
- A master can have one or many dependencies
- If no master is found for a token, then its master is the governor

Parsing is done through several passes:

1. First pass define direct dependencies from left to right
2. Second pass define direct dependencies from right to left
3. Third pass consolidate linked indirect dependencies using existing masters
4. Final pass consolidate unlinked indirect dependencies

#### Detectors

Starting from here, some detectors handle further analysis of the text. They're in charge to add some metadata to the analysis, such as the sentiment score and label.

These detectors can work at three different levels:

- the token level
- the sentence level
- the text (global) level

Token level detectors add attributes to each token (sentiment and emphasis scores, normalized token...).

Sentence level detectors work accross many tokens (negation detection, entity recognition, sentiment analysis...).

Global level detectors (there are none yet) are supposed to provide a global analysis of the whole text: topics, global sentiment labelling...

## Lexicons

Minimal version for the browser contains only a few thousands terms extracted from the full version, and filtered using:

- the list of the 10000 most common English words [an extract](https://github.com/first20hours/google-10000-english) from the [Google's Trillion Word Corpus](http://storage.googleapis.com/books/ngrams/books/datasetsv2.html)
- the list of scored sentiments words
- Compendium suffixes detector
- Compendium embedded knowledge

Full version for Node.js uses the lexicon from Mark Watson's FastTag (around 90 000 terms).

## Useful datasets/online APIs to check out for testing

- [Stanford CoreNLP online PoS tagger](http://nlp.stanford.edu:8080/parser/index.jsp)
