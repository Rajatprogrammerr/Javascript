
# JavaScript Coding Interview Questions with Solutions

## 1. Reverse a String
```js
function reverseString(str) {
  return str.split('').reverse().join('');
}
console.log(reverseString("hello")); // "olleh"
```

## 2. Check for Palindrome
```js
function isPalindrome(str) {
  const reversed = str.split('').reverse().join('');
  return str === reversed;
}
console.log(isPalindrome("madam")); // true
```

## 3. Count Occurrences of Each Character
```js
function countChars(str) {
  const count = {};
  for (let char of str) {
    count[char] = (count[char] || 0) + 1;
  }
  return count;
}
```

## 4. Find Max and Min in Array
```js
const arr = [3, 7, 2, 9, 4];
console.log(Math.max(...arr));
console.log(Math.min(...arr));
```

## 5. Remove Duplicates from Array
```js
const arr = [1, 2, 2, 3, 4, 4];
const unique = [...new Set(arr)];
console.log(unique);
```

## 6. FizzBuzz
```js
for (let i = 1; i <= 100; i++) {
  let out = "";
  if (i % 3 === 0) out += "Fizz";
  if (i % 5 === 0) out += "Buzz";
  console.log(out || i);
}
```

## 7. Find the Missing Number
```js
function findMissing(arr) {
  const n = arr.length + 1;
  const total = (n * (n + 1)) / 2;
  const sum = arr.reduce((a, b) => a + b, 0);
  return total - sum;
}
console.log(findMissing([1, 2, 4, 5])); // 3
```

## 8. Flatten a Nested Array
```js
function flatten(arr) {
  return arr.reduce((acc, val) => acc.concat(Array.isArray(val) ? flatten(val) : val), []);
}
console.log(flatten([1, [2, [3, 4]], 5]));
```

## 9. Find First Non-Repeating Character
```js
function firstNonRepeat(str) {
  for (let char of str) {
    if (str.indexOf(char) === str.lastIndexOf(char)) return char;
  }
  return null;
}
```

## 10. Debounce Function
```js
function debounce(fn, delay) {
  let timer;
  return function(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}
```

## 11. Throttle Function
```js
function throttle(fn, limit) {
  let flag = true;
  return function(...args) {
    if (flag) {
      fn(...args);
      flag = false;
      setTimeout(() => flag = true, limit);
    }
  };
}
```

## 12. Implement a Custom map() Function
```js
Array.prototype.myMap = function(callback) {
  const result = [];
  for (let i = 0; i < this.length; i++) {
    result.push(callback(this[i], i, this));
  }
  return result;
};
console.log([1, 2, 3].myMap(x => x * 2)); // [2, 4, 6]
```

## 13. Check Anagram
```js
function isAnagram(a, b) {
  return a.split('').sort().join('') === b.split('').sort().join('');
}
console.log(isAnagram("listen", "silent")); // true
```

## 14. Find Intersection of Two Arrays
```js
const arr1 = [1, 2, 3, 4];
const arr2 = [3, 4, 5];
const intersection = arr1.filter(x => arr2.includes(x));
console.log(intersection); // [3, 4]
```

## 15. Frequency Sort
```js
function frequencySort(arr) {
  const freq = {};
  arr.forEach(x => freq[x] = (freq[x] || 0) + 1);
  return arr.sort((a, b) => freq[b] - freq[a]);
}
```

## 16. Closure Counter
```js
function createCounter() {
  let count = 0;
  return function() {
    count++;
    console.log(count);
  };
}
const counter = createCounter();
counter(); // 1
counter(); // 2
```

## 17. Promise Chaining Example
```js
Promise.resolve(1)
  .then(x => x + 1)
  .then(x => { throw new Error("Oops"); })
  .catch(e => console.log("Caught:", e.message))
  .then(() => console.log("Done"));
```

## 18. Async/Await Example
```js
async function fetchData() {
  return new Promise(resolve => setTimeout(() => resolve("Data Loaded"), 1000));
}
(async function main() {
  console.log("Start");
  const result = await fetchData();
  console.log(result);
  console.log("End");
})();
```

## 19. Deep Clone an Object
```js
const obj = { a: 1, b: { c: 2 } };
const clone = JSON.parse(JSON.stringify(obj));
clone.b.c = 10;
console.log(obj.b.c); // 2
```

## 20. Find Duplicates in Array
```js
function findDuplicates(arr) {
  return arr.filter((item, index) => arr.indexOf(item) !== index);
}
console.log(findDuplicates([1, 2, 3, 2, 4, 1]));
```

## 21. Custom Promise.all Implementation
```js
function myPromiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let count = 0;
    promises.forEach((p, i) => {
      Promise.resolve(p)
        .then(val => {
          results[i] = val;
          count++;
          if (count === promises.length) resolve(results);
        })
        .catch(reject);
    });
  });
}
```

## 22. Group Objects by Property
```js
const people = [
  { name: "Alice", age: 20 },
  { name: "Bob", age: 30 },
  { name: "Carol", age: 20 }
];
const grouped = people.reduce((acc, p) => {
  acc[p.age] = acc[p.age] || [];
  acc[p.age].push(p.name);
  return acc;
}, {});
console.log(grouped);
```

## 23. Currying Function
```js
function add(a) {
  return function(b) {
    return function(c) {
      return a + b + c;
    };
  };
}
console.log(add(2)(3)(4)); // 9
```

## 24. Event Loop Order
```js
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
console.log("D");
// Output: A D C B
```

## 25. Implement Memoization
```js
function memoize(fn) {
  const cache = {};
  return function(...args) {
    const key = JSON.stringify(args);
    if (cache[key]) return cache[key];
    const result = fn(...args);
    cache[key] = result;
    return result;
  };
}

const slowSquare = n => {
  console.log("Calculating...");
  return n * n;
};
const fastSquare = memoize(slowSquare);
console.log(fastSquare(5)); // Calculates
console.log(fastSquare(5)); // Cached
```
