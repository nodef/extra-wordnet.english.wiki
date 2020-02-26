Adverb exceptions of [English WordNet] as [Lists].
> Formats: [default], [min], [lists], [lists.min].

```javascript
const ADVERB_EXCEPTIONS = require('@extra-wordnet.english/adverb-exceptions.lists');
// [[word], [exception]]

console.log(ADVERB_EXCEPTIONS[0][0], '=>', ADVERB_EXCEPTIONS[1][0]);
// best => well

console.log(ADVERB_EXCEPTIONS[0][1], '=>', ADVERB_EXCEPTIONS[1][1]);
// better => well

console.log(ADVERB_EXCEPTIONS[0][4], '=>', ADVERB_EXCEPTIONS[1][4]);
// further => far
```

### references

- Princeton University "About WordNet." [WordNet]. Princeton University. 2010. 

[English WordNet]: https://https://www.npmjs.com/package/extra-wordnet.english
[Lists]: https://www.npmjs.com/package/@extra-lists/is
[default]: https://www.npmjs.com/package/@extra-wordnet.english/adverb-exceptions.lists
[min]: https://www.npmjs.com/package/@extra-wordnet.english/adverb-exceptions.lists.min
[WordNet]: https://wordnet.princeton.edu/wordnet/
