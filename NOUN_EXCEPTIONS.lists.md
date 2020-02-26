Noun exceptions of [English WordNet] as [Lists].
> Formats: [default], [min], [lists], [lists.min].

```javascript
const NOUN_EXCEPTIONS = require('@extra-wordnet.english/noun-exceptions.lists');
// [[word], [exception]]

console.log(NOUN_EXCEPTIONS[0][1], '=>', NOUN_EXCEPTIONS[1][1]);
// abaci => abacus

console.log(NOUN_EXCEPTIONS[0][14], '=>', NOUN_EXCEPTIONS[1][14]);
// acre-feet => acre-foot

console.log(NOUN_EXCEPTIONS[0][247], '=>', NOUN_EXCEPTIONS[1][247]);
// broadcast_media => broadcast_medium

console.log(NOUN_EXCEPTIONS[0][700], '=>', NOUN_EXCEPTIONS[1][700]);
// figs. => fig.
```

### references

- Princeton University "About WordNet." [WordNet]. Princeton University. 2010. 

[English WordNet]: https://https://www.npmjs.com/package/extra-wordnet.english
[Lists]: https://www.npmjs.com/package/@extra-lists/is
[default]: https://www.npmjs.com/package/@extra-wordnet.english/noun-exceptions.lists
[min]: https://www.npmjs.com/package/@extra-wordnet.english/noun-exceptions.lists.min
[lists]: https://www.npmjs.com/package/@extra-wordnet.english/noun-exceptions.lists
[lists.min]: https://www.npmjs.com/package/@extra-wordnet.english/noun-exceptions.lists.min
[WordNet]: https://wordnet.princeton.edu/wordnet/
