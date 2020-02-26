Compares 2 numbers.

```javascript
number.compare(n1, n2);
// n1: first number
// n2: second number
// --> -1: n1<n2, 0: n1=n2, 1: n1>n2
```

```javascript
const number = require('extra-number');

number.compare(10, 12);
// -1

number.compare(12, 12);
// 0

number.compare(17, 12);
// 1
```
