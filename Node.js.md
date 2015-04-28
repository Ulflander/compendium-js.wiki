
If you wish to work on NLP on server side, I strongly suggest to use the Stanford CoreNLP tools. It is in my point of view the best-in-class PoS tagger and coreference resolution system. Here is a [simple node.js wrapper for it](https://github.com/xissy/node-stanford-simple-nlp).

If you still want to use Compendium (because of its features), here is how to install it:

    npm install --save compendium-js

and then you can use it simply like this:

    var compendium = require('compendium-js');
        
    console.log(compendium.analyse('Hello world'));
