# new Map 
IS th way to create an object with another way and its diffirent only in working and syntaxis

``` js 
let map = new Map([
    ["apple","500" ]
    ["banana","2500" ]
    ["orange","3500" ]
])

console.log(map)
// MAp(3) {"aplle" => 500,"banana" => 2500 , "orange" => 3500}
```

# new Map() methods 
- new Map() create a Map
``` js 
let map = new Map([["apple","500"]])// Map(1) {apple => 500}

```
- set () set the values and keys in map
``` js 
let map = new Map([["apple","500"]])

map.set("banana","100")

console.log(map)// Map(1) {apple => 500 , banana => 200}
```
- delete() delete or remove the element of map 
``` js 
let map = new Map([["apple","500"]])

map.delete("apple")

console.log(map)//Map(0) {}

```
- has() it works like inludes it his this key its output true if no flase 
``` js 
let map = new Map([["apple","500"]])

console.log(map.has(apple))//true
```
- ForEach() calls function 
each key and value in a map
``` js 
let map = new Map([["apple","500"]])
let str= ""
console.log(map.forEach((elem,ind), => text += ind + " = " + elem ))//apple = 500

```
- entrie () it make the 
objects of array 
``` js 
let map = new Map([["apple","500"]])

console.log(map.entrien())//{[apple]}

```

- size() show the size of map 

``` js 
let map = new Map([["apple","500"]])

console.log(map.size())//1
```
