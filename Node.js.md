
If you want to do some NLP on server side, I strongly suggest to use the Stanford CoreNLP tools. It's probably (as of April 2015) the best-in-class PoS tagger and coreference resolution system. Here is a [simple node.js wrapper for it](https://github.com/xissy/node-stanford-simple-nlp).

If you still want to use Compendium (because of its features), here is how to install it:

    npm install --save compendium-js

and then you can use it simply like this:

    var compendium = require('compendium-js');
        
    console.log(compendium.analyse('Hello world'));
