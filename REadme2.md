# new Set()
its another way to create an array 

# new set methods()
- new Set() create a set
```js
let set = new Set([1,2,3,4,5])


console.log(set);
//Set(5) { 1, 2, 3, 4, 5 }
 ```
- add() to add a new element
```js
let set = new Set([1,2,3,4,5])

set.add(6)

console.log(set);
//Set(6) { 1, 2, 3, 4, 5, 6}
 ```
-delete() delet element form set
```js
let set = new Set([1,2,3,4,5])

set.delete(5)

console.log(set);
//Set(5) { 1, 2, 3, 4,}
 ```
-has() if it has the element it say true 
```js
let set = new Set([1,2,3,4,5])


console.log(set.has(5));
//true

 ```
-forEach() it's create a callback function
```js
let  fruits = new Set(["apple", "banana", "orange"]);
fruits.forEach(fruit => {
  console.log(fruit);
});
//apple
//banana
//orange
//Value: apple
//Value: banana
//Value: orange
//Total fruits: 3
 ```
-values() returns the values 
```js
let  colors = new Set(["red", "green", "blue"]);

for (let  color of colors.values()) {
  console.log(color);
}
// red green blue 
 ```
-size() say the size 
```js
let  animals = new Set(["cat", "dog", "bird", "cat"]);

console.log(animals.size); // Output: 3
 ```