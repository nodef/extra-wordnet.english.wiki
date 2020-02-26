Adjective exceptions of [English WordNet] as [Lists].
> Formats: [default], [min], [lists], [lists.min].

```javascript
const ADJECTIVE_EXCEPTIONS = require('@extra-wordnet.english/adjective-exceptions.lists');
// [[word], [exception]]

console.log(ADJECTIVE_EXCEPTIONS[0][3], '=>', ADJECTIVE_EXCEPTIONS[1][3]);
// airiest => airy

console.log(ADJECTIVE_EXCEPTIONS[0][4], '=>', ADJECTIVE_EXCEPTIONS[1][4]);
// all-arounder => all-arounder

console.log(ADJECTIVE_EXCEPTIONS[0][45], '=>', ADJECTIVE_EXCEPTIONS[1][45]);
// better => good,well
```

### references

- Princeton University "About WordNet." [WordNet]. Princeton University. 2010. 

[English WordNet]: https://https://www.npmjs.com/package/extra-wordnet.english
[Lists]: https://www.npmjs.com/package/@extra-lists/is
[default]: https://www.npmjs.com/package/@extra-wordnet.english/adjective-exceptions.lists
[min]: https://www.npmjs.com/package/@extra-wordnet.english/adjective-exceptions.lists.min
[lists]: https://www.npmjs.com/package/@extra-wordnet.english/adjective-exceptions.lists
[lists.min]: https://www.npmjs.com/package/@extra-wordnet.english/adjective-exceptions.lists.min
[WordNet]: https://wordnet.princeton.edu/wordnet/
