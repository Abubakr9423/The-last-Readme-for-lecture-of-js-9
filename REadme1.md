# new  Date in js 
```the new date in js has 4 ways to create :```

1️⃣ new Date()

```//it will show to us todays day but the clock wiil be 5 hours last than now ```

2️⃣ new Date(millisecond) 

```// count how milisecond is past from january 1 , 1970 ```

3️⃣ new Date (string) 

```// we put the date in a strign and it show it ```

4️⃣ new Date ( year,month,day,hours,minutes,seconds,millisecond) 

```// we say the year month day hour second millisecond and it will show it but if we put 11 it show to us 12 because he count the month from 0 to 11```

# new Date methods get 
- getFullYear()
```we put year ```

- getMonth()
```we put month```

- getDate()
```we put the date```

- getDay()
```we put the day from 0-6```

- getHours()
```we put the hour```

- getMinutes()
```we put the minutes```

- getSecond()
```we put seconds```

- getMilliseconds()
```we put milliseconds```

- getTime()
``` we put time milliseconds since january 1,1970```

for example:
```js
let date = new Date()

console.log(date.getFullYEa()) // 2025
console.log(date.getMonth()) // 09
console.log(date.getDate()) // 29
console.log(date.getHours()) // 12
```

# new date set methods 
- setDate()
``` we set the day 1-31 ```
- setFullYear()
```we set the year  ```
- setHours()
``` set the hours ```
- setMilliseconds()
``` set milliseconds ```
- setMinutes()
``` set minutes  ```
- setMonth()
``` set month```
- setSeconds()
``` set seconds```
- setTime()
``` set time in milliseconds form january 1 of 1970```

For example:
```js 
let date = new Date()

date.setDate(26)
date.setFullYear(2009)
date.setHours(12)
date.setmilliseconds(123)
date.setMinutes(59)
date.setMonth(11)
date.setSeconds(59)


console.log(date) //2009-12-26T07:59:59.123Z
```
