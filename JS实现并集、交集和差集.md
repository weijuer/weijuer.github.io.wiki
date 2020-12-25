# 使用JS实现并集（Union）、交集（Intersect）和差集（Difference）。

## ES7版
```javascript
let a = [1,2,3];
let b = [2,4,5];
// 并集
console.log(a.concat(b.filter(v => !a.includes(v))));//[1, 2, 3, 4, 5]
// 交集
console.log(a.filter(v => b.includes(v)));// [2]
// 差集
console.log(a.filter(v => !b.includes(v)));//[1, 3]
```

## ES6版
```javascript
let a = [1,2,3], b = [4,3,2];

let aSet = new Set(a);
let bSet = new Set(b);

// 并集
let union = Array.from(new Set([...a, ...b]));
console.log(union); // [1, 2, 3, 4]

// 交集
let intersect = Array.from(new Set(a.filter(x => bSet.has(x))));
console.log(intersection); // [2]

// 差集
let difference = new Set(a.filter(x => !bSet.has(x)));
console.log(difference) // [1]
```

## ES5版
```javascript
var a = [1,2,3];
var b = [2,4,5];

// 并集
var union = a.concat(b.filter(function(v) {
    return a.indexOf(v) === -1
}))
// 交集
var intersection = a.filter(function(v){ 
    return b.indexOf(v) > -1 
}) 
// 差集
var difference = a.filter(function(v){ 
    return b.indexOf(v) === -1 
})
console.log(union); // [1,2,3,4,5]
console.log(intersection); // [2]
console.log(difference); // [1,3]
```
