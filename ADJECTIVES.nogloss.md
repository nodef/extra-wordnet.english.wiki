Adjective data of [English WordNet] as [Map] (no gloss).
> Formats: [default], [min], [nogloss], [nogloss.min].

```javascript
const ADJECTIVES = require('@extra-wordnet.english/adjectives.nogloss');
// Map {synset_offset => {lex_filenum, ss_type, w_cnt, words, p_cnt, pointers}}
// {words: {word, lex_id}}
// {pointers: {pointer_symbol, synset_offset, pos, source, target}}

ADJECTIVES.get(1740);
// { lex_filenum: 0,
//   ss_type: 'a',
//   w_cnt: 1,
//   words: [ { word: 'able', lex_id: 0 } ],
//   p_cnt: 5,
//   pointers:
//    [ { pointer_symbol: '=',
//        synset_offset: 5207437,
//        pos: 'n',
//        source: 0,
//        target: 0 },
//      { pointer_symbol: '=',
//        synset_offset: 5624029,
//        pos: 'n',
//        source: 0,
//        target: 0 },
//      { pointer_symbol: '+',
//        synset_offset: 5624029,
//        pos: 'n',
//        source: 1,
//        target: 1 },
//      { pointer_symbol: '+',
//        synset_offset: 5207437,
//        pos: 'n',
//        source: 1,
//        target: 1 },
//      { pointer_symbol: '!',
//        synset_offset: 2098,
//        pos: 'a',
//        source: 1,
//        target: 1 } ],
//   gloss: '(usually followed by `to\') having the necessary means or skill or know-how or authority to do something; "able to swim"; "she was able to program her computer"; "we were at last able to buy a car"; "able to get a grant for the project"' }

ADJECTIVES.get(2098);
// { lex_filenum: 0,
//   ss_type: 'a',
//   w_cnt: 1,
//   words: [ { word: 'unable', lex_id: 0 } ],
//   p_cnt: 2,
//   pointers:
//    [ { pointer_symbol: '=',
//        synset_offset: 5207437,
//        pos: 'n',
//        source: 0,
//        target: 0 },
//      { pointer_symbol: '!',
//        synset_offset: 1740,
//        pos: 'a',
//        source: 1,
//        target: 1 } ],
//   gloss: '(usually followed by `to\') not having the necessary means or skill or know-how; "unable to get to town without a car"; "unable to obtain funds"' }

ADJECTIVES.get(3167317);
// { lex_filenum: 44,
//   ss_type: 'a',
//   w_cnt: 1,
//   words: [ { word: 'unsaponified', lex_id: 0 } ],
//   p_cnt: 2,
//   pointers:
//    [ { pointer_symbol: '!',
//        synset_offset: 3167204,
//        pos: 'a',
//        source: 1,
//        target: 1 },
//      { pointer_symbol: '<',
//        synset_offset: 539651,
//        pos: 'v',
//        source: 1,
//        target: 1 } ],
//   gloss: 'not converted into soap; "unsaponified fat"' }
```

### references

- Princeton University "About WordNet." [WordNet]. Princeton University. 2010. 

[English WordNet]: https://https://www.npmjs.com/package/extra-wordnet.english
[Map]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map
[default]: https://www.npmjs.com/package/@extra-wordnet.english/adjectives
[min]: https://www.npmjs.com/package/@extra-wordnet.english/adjectives.min
[nogloss]: https://www.npmjs.com/package/@extra-wordnet.english/adjectives.nogloss
[nogloss.min]: https://www.npmjs.com/package/@extra-wordnet.english/adjectives.nogloss.min
[WordNet]: https://wordnet.princeton.edu/wordnet/
