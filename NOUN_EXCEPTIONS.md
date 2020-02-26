Noun exceptions of [English WordNet] as [Map].
> Formats: [default], [min], [lists], [lists.min].

```javascript
const NOUN_EXCEPTIONS = require('@extra-wordnet.english/noun-exceptions');
// Map {word => exception}

NOUN_EXCEPTIONS.get('abaci');
// 'abacus'

NOUN_EXCEPTIONS.get('acre-feet');
// 'acre-foot'

NOUN_EXCEPTIONS.get('broadcast_media');
// 'broadcast_medium'

NOUN_EXCEPTIONS.get('figs.');
// 'fig.'
```

### references

- Princeton University "About WordNet." [WordNet]. Princeton University. 2010. 

[English WordNet]: https://https://www.npmjs.com/package/extra-wordnet.english
[Map]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map
[default]: https://www.npmjs.com/package/@extra-wordnet.english/noun-exceptions
[min]: https://www.npmjs.com/package/@extra-wordnet.english/noun-exceptions.min
[lists]: https://www.npmjs.com/package/@extra-wordnet.english/noun-exceptions.lists
[lists.min]: https://www.npmjs.com/package/@extra-wordnet.english/noun-exceptions.lists.min
[WordNet]: https://wordnet.princeton.edu/wordnet/