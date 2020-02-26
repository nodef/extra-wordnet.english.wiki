Verb exceptions of [English WordNet] as [Lists].
> Formats: [default], [min], [lists], [lists.min].

```javascript
const VERB_EXCEPTIONS = require('@extra-wordnet.english/verb-exceptions.lists');
// [[word], [exception]]

console.log(VERB_EXCEPTIONS[0][11], '->', VERB_EXCEPTIONS[1][11]);
// accompanied -> accompany

console.log(VERB_EXCEPTIONS[0][6], '->', VERB_EXCEPTIONS[1][6]);
// about-shipped -> about-ship

console.log(VERB_EXCEPTIONS[0][29], '->', VERB_EXCEPTIONS[1][29]);
// allowed_for -> allow_for

console.log(VERB_EXCEPTIONS[0][39], '->', VERB_EXCEPTIONS[1][39]);
// appalled -> appal,appall
```

### references

- Princeton University "About WordNet." [WordNet]. Princeton University. 2010. 

[English WordNet]: https://https://www.npmjs.com/package/extra-wordnet.english
[Lists]: https://www.npmjs.com/package/@extra-lists/is
[default]: https://www.npmjs.com/package/@extra-wordnet.english/verb-exceptions.lists
[min]: https://www.npmjs.com/package/@extra-wordnet.english/verb-exceptions.lists.min
[lists]: https://www.npmjs.com/package/@extra-wordnet.english/verb-exceptions.lists
[lists.min]: https://www.npmjs.com/package/@extra-wordnet.english/verb-exceptions.lists.min
[WordNet]: https://wordnet.princeton.edu/wordnet/
