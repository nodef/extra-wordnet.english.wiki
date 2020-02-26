Verb exceptions of [English WordNet] as [Map].
> Formats: [default], [min], [lists], [lists.min].

```javascript
const VERB_EXCEPTIONS = require('@extra-wordnet.english/verb-exceptions');
// Map {word => exception}

VERB_EXCEPTIONS.get('accompanied');
// 'accompany'

VERB_EXCEPTIONS.get('about-shipped');
// 'about-ship'

VERB_EXCEPTIONS.get('allowed_for');
// 'allow_for'

VERB_EXCEPTIONS.get('appalled');
// 'appal,appall'
```

### references

- Princeton University "About WordNet." [WordNet]. Princeton University. 2010. 

[English WordNet]: https://https://www.npmjs.com/package/extra-wordnet.english
[Map]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map
[default]: https://www.npmjs.com/package/@extra-wordnet.english/verb-exceptions
[min]: https://www.npmjs.com/package/@extra-wordnet.english/verb-exceptions.min
[lists]: https://www.npmjs.com/package/@extra-wordnet.english/verb-exceptions.lists
[lists.min]: https://www.npmjs.com/package/@extra-wordnet.english/verb-exceptions.lists.min
[WordNet]: https://wordnet.princeton.edu/wordnet/
