# JavaScript Notes





## 01 - Variables
Variables are containers used to store data.

[ let , const , var ]
there is a big difference  between these variables 
Variables are containers used to store data.

### let

Used for values that can change.
```javascript
let username = "Mohamed";

console.log(username);  // mohamed

username = "Ahmed";

console.log(username); // Ahmed
```

### const


Used for values that should not change.
```javascript
const pi = 3.14;

console.log(pi);
```
### var

Old way to declare variables.

```javascript
var age = 25;

console.log(age);
```
[ now its not used because the override issues ]


## Data Types

### String
```javascript
let name = "Mohamed";

```
### Number
```javascript
let age = 25;
```

### Boolean
```javascript
let isStudent = true;
```

### Undefined
```javascript
let x;

console.log(x);
```
### Null

```javascript
let user = null;
```

# 04 - Operators

## Arithmetic Operators

Used for mathematical operations.

| Operator | Meaning | Example | Result |
|----------|---------|---------|--------|
| + | Addition | 5 + 3 | 8 |
| - | Subtraction | 5 - 3 | 2 |
| * | Multiplication | 5 * 3 | 15 |
| / | Division | 6 / 2 | 3 |
| % | Modulus | 10 % 3 | 1 |
|**| power  

---

## Practice 1

```javascript
let x = 10;
let y = 3;

console.log(x + y);
console.log(x - y);
console.log(x * y);
console.log(x / y);
console.log(x % y);
```

## Assignment Operators

Used to assign values to variables.

| Operator | Meaning | Example | Result |
|----------|---------|---------|--------|
| =  | Assign               | let x = 5:           | x = 5 |
| += | Add and assign       | let x = 5;   x += 3  | x = 8 |
| -= | Subtract and assign  | let x = 5;   x -= 3  | x = 2 |
| *= | Multiply and assign  | let x = 5;   x *= 3  | x = 15|
| /= | Divide and assign    | let x = 6;   x /= 2  | x = 3 |
| %= | Modulus and assign   | let x = 10;  x %= 3  | x = 1 |
| **=| Exponent and assign  | let x = 2;   x **= 3 | x = 8 |



## Comparison Operators

Used to compare two values.
Returns `true` or `false`.

| Operator | Meaning |              Example | Result |
|----------|---------|              ---------|--------|
| ==  |  Equal to                   | 5 == "5" | true |
| === | Strict equal                | 5 === "5" | false |
| !=  | Not equal                   | 5 != 3 | true |
| !== | Strict not equal            | 5 !== "5" | true |
| >   | Greater than                | 10 > 5   | true |
| <   | Less than                   | 10 < 5   | false|
| >=  | Greater than or equal       | 10 >= 10 | true |
| <=  | Less than or equal          | 5 <= 10  | true |

---

## Practice 1

```javascript
let x = 10;
let y = 5;

console.log(x == y);
console.log(x != y);
console.log(x > y);
console.log(x < y);
console.log(x >= y);
console.log(x <= y);
```

---

## Practice 2

```javascript
console.log(5 == "5");   // true
console.log(5 === "5");  // false
console.log(5 != "5");   // false
console.log(5 !== "5");  // true
```
## Logical Operators

Used to combine or reverse boolean expressions.
Returns `true` or `false`.

| Operator | Meaning | Example | Result |
|----------|---------|---------|--------|
| && | Logical AND | true && false | false |
| \|\| | Logical OR | true \|\| false | true |
| ! | Logical NOT | !true | false |

---

## Practice 1

```javascript
let x = 10;
let y = 5;

console.log(x > y && x < 20);
console.log(x > y || x < 5);
console.log(!(x > y));
```

---

## Practice 2

```javascript
let age = 20;
let hasID = true;

console.log(age >= 18 && hasID); // true
console.log(age < 18 || hasID);  // true
console.log(!hasID);             // false
```

---

> **Note**
>
> - `&&` → Returns `true` only if **both** conditions are `true`.
> - `||` → Returns `true` if **at least one** condition is `true`.
> - `!` → Reverses the boolean value (`true` ↔ `false`).






## Increment / Decrement Operators

Used to increase or decrease a variable by `1`.

| Operator | Meaning | Example | Result |
|----------|---------|---------|--------|
| ++ | Increment | let x = 5;<br>++x | x = 6 |
| ++ | Post Increment | let x = 5;<br>x++ | x = 6 (after use) |
| -- | Decrement | let x = 5;<br>--x | x = 4 |
| -- | Post Decrement | let x = 5;<br>x-- | x = 4 (after use) |

---

## Practice 1

```javascript
let x = 5;

console.log(++x); // 6
console.log(--x); // 5
```

---

## Practice 2

```javascript
let x = 5;

console.log(x++); // 5
console.log(x);   // 6

console.log(x--); // 6
console.log(x);   // 5
```

---

> **Note**
>
> - `++x` → Increment first, then use the value.
> - `x++` → Use the value first, then increment.
> - `--x` → Decrement first, then use the value.
> - `x--` → Use the value first, then decrement.



## Operator Precedence

Determines the order in which operators are evaluated.

| Precedence | Operator | Description | Example |
|------------|----------|-------------|---------|
| 1 | () | Parentheses | (2 + 3) * 4 |
| 2 | ++ -- | Increment / Decrement | ++x |
| 3 | ** | Exponentiation | 2 ** 3 |
| 4 | * / % | Multiplication, Division, Modulus | 10 * 2 |
| 5 | + - | Addition, Subtraction | 10 + 5 |
| 6 | > < >= <= | Comparison | x > y |
| 7 | == != === !== | Equality | x === y |
| 8 | && | Logical AND | true && false |
| 9 | \|\| | Logical OR | true \|\| false |
| 10 | = += -= *= /= %= **= | Assignment | x += 5 |

---

## Practice 1

```javascript
console.log(2 + 3 * 4);      // 14
console.log((2 + 3) * 4);    // 20
console.log(10 - 2 * 3);     // 4
```

---

## Practice 2

```javascript
let x = 5;

console.log(x + 2 * 3);      // 11
console.log((x + 2) * 3);    // 21
console.log(2 ** 3 * 2);     // 16
```

---

> **Note**
>
> - `()` has the highest precedence.
> - `*`, `/`, `%` are evaluated before `+` and `-`.
> - Comparison operators are evaluated before logical operators.
> - Assignment operators have one of the lowest precedences.
> - When operators have the same precedence, JavaScript usually evaluates them from **left to right**.
> - **Exception:** `**` (Exponentiation) is evaluated from **right to left**.



# 05 - Conditions

## if Statement

Executes a block of code if a condition is `true`.

### Syntax

```javascript
if (condition) {
    // code
}
```

---

## Practice 1

```javascript
let age = 20;

if (age >= 18) {
    console.log("Adult");
}
```

## if...else Statement

Executes one block if the condition is `true`, otherwise executes another block.

### Syntax

```javascript
if (condition) {
    // code
} else {
    // code
}
```

---

## Practice 1

```javascript
let age = 16;

if (age >= 18) {
    console.log("Adult");
} else {
    console.log("Minor");
}
```


## else if Statement

Checks multiple conditions.

### Syntax

```javascript
if (condition1) {
    // code
} else if (condition2) {
    // code
} else {
    // code
}
```

---

## Practice 1

```javascript
let score = 85;

if (score >= 90) {
    console.log("A");
} else if (score >= 80) {
    console.log("B");
} else if (score >= 70) {
    console.log("C");
} else {
    console.log("Fail");
}
```

## switch Statement

Used to execute different code based on different values.

### Syntax

```javascript
switch (expression) {
    case value1:
        // code
        break;

    case value2:
        // code
        break;

    default:
        // code
}
```

---

## Practice 1

```javascript
let day = 3;

switch (day) {
    case 1:
        console.log("Saturday");
        break;

    case 2:
        console.log("Sunday");
        break;

    case 3:
        console.log("Monday");
        break;

    default:
        console.log("Invalid Day");
}
```

---

> **Note**
>
> - `break` stops the execution.
> - `default` runs if no case matches.


## switch Statement

Used to execute different code based on different values.

### Syntax

```javascript
switch (expression) {
    case value1:
        // code
        break;

    case value2:
        // code
        break;

    default:
        // code
}
```

---

## Practice 1

```javascript
let day = 3;

switch (day) {
    case 1:
        console.log("Saturday");
        break;

    case 2:
        console.log("Sunday");
        break;

    case 3:
        console.log("Monday");
        break;

    default:
        console.log("Invalid Day");
}
```

---

> **Note**
>
> - `break` stops the execution.
> - `default` runs if no case matches.



## Ternary Operator

A shorthand for `if...else`.

### Syntax

```javascript
condition ? expression1 : expression2;
```

---

## Practice 1

```javascript
let age = 20;

let message = age >= 18 ? "Adult" : "Minor";

console.log(message);
```

---

## Practice 2

```javascript
let number = 8;

console.log(number % 2 === 0 ? "Even" : "Odd");
```

---

> **Note**
>
> - Use the ternary operator for simple conditions.
> - Avoid using it for complex logic.


## Falsy Values

Falsy values are converted to `false` in a boolean context.

| Value | Description |
|-------|-------------|
| `false` | Boolean false |
| `0` | Number zero |
| `-0` | Negative zero |
| `0n` | BigInt zero |
| `""` | Empty string |
| `null` | No value |
| `undefined` | Variable with no value |
| `NaN` | Not a Number |

---

## Truthy Values

All values are **truthy** except the falsy values above.

Examples:

```javascript
true
1
-1
"Hello"
" "
[]
{}
function() {}
```

---

## Practice 1

```javascript
if (0) {
    console.log("True");
} else {
    console.log("False");
}
```

**Output**

```text
False
```

---

## Practice 2

```javascript
let name = "";

if (name) {
    console.log("Welcome");
} else {
    console.log("Please enter your name");
}
```

**Output**

```text
Please enter your name
```

---

## Practice 3

```javascript
let items = [];

if (items) {
    console.log("Truthy");
}
```

**Output**

```text
Truthy
```

---

> **Note**
>
> - Only **8 values** are falsy in JavaScript.
> - Empty arrays `[]` are **truthy**.
> - Empty objects `{}` are **truthy**.
> - Non-empty strings are **truthy**, even `"0"` and `"false"`.


## for Loop

Repeats a block of code for a specified number of times.

### Syntax

```javascript
for (initialization; condition; increment) {
    // code
}
```

---

## Practice 1

```javascript
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

**Output**

```text
1
2
3
4
5
```




## while Loop

Repeats a block of code while a condition is `true`.

### Syntax

```javascript
while (condition) {
    // code
}
```

---

## Practice 1

```javascript
let i = 1;

while (i <= 5) {
    console.log(i);
    i++;
}
```

**Output**

```text
1
2
3
4
5
```

## do...while Loop

Executes the code once, then repeats while the condition is `true`.

### Syntax

```javascript
do {
    // code
} while (condition);
```

---

## Practice 1

```javascript
let i = 1;

do {
    console.log(i);
    i++;
} while (i <= 5);
```

**Output**

```text
1
2
3
4
5
```

---

> **Note**
>
> - `do...while` executes **at least once**, even if the condition is `false`.


## break Statement

Stops the loop immediately.

### Syntax

```javascript
break;
```

---

## Practice 1

```javascript
for (let i = 1; i <= 10; i++) {

    if (i === 5) {
        break;
    }

    console.log(i);
}
```

**Output**

```text
1
2
3
4
```


## continue Statement

Skips the current iteration and continues with the next one.

### Syntax

```javascript
continue;
```

---

## Practice 1

```javascript
for (let i = 1; i <= 5; i++) {

    if (i === 3) {
        continue;
    }

    console.log(i);
}
```

**Output**

```text
1
2
4
5
```


## Nested Loops

A loop inside another loop.

### Syntax

```javascript
for (...) {

    for (...) {
        // code
    }

}
```

---

## Practice 1

```javascript
for (let i = 1; i <= 3; i++) {

    for (let j = 1; j <= 3; j++) {
        console.log(i, j);
    }

}
```

**Output**

```text
1 1
1 2
1 3
2 1
2 2
2 3
3 1
3 2
3 3
```

## Patterns

# Right Triangle

```javascript
for (let i = 1; i <= 5; i++) {

    let pattern = "";

    for (let j = 1; j <= i; j++) {
        pattern += "*";
    }

    console.log(pattern);
}
```


الدائرة الخارجية (i) مسؤولة عن عدد الصفوف.


i = 1
i = 2
i = 3
i = 4
i = 5


أما الدائرة الداخلية (j) فهي مسؤولة عن عدد النجوم.

Row 1 → *
Row 2 → **
Row 3 → ***

Stars = Row Number


# Inverted Triangle

*****
****
***
**
*

```javascript
for (let i = 5; i >= 1; i--) {

    let pattern = "";

    for (let j = 1; j <= i; j++) {
        pattern += "*";
    }

    console.log(pattern);
}
```
الفكرة

عدد الصفوف ثابت = 5

لكن عدد النجوم يقل كل مرة.

Row 1 → *****
Row 2 → ****
Row 3 → ***

## Pyramid

    *
   ***
  *****
 *******
*********


```javascript
for (let i = 1; i <= 5; i++) {

    let pattern = "";

    // Spaces
    for (let j = 1; j <= 5 - i; j++) {
        pattern += " ";
    }

    // Stars
    for (let j = 1; j <= i * 2 - 1; j++) {
        pattern += "*";
    }

    console.log(pattern);
}
```

التفكير

كل صف فيه حاجتين:

أولاً Spaces

Row 1 → 4
Row 2 → 3
Row 3 → 2
Row 4 → 1
Row 5 → 0

لاحظ
Spaces = n - i

ثانياً Stars


Row 1 → 1

Row 2 → 3

Row 3 → 5

Row 4 → 7

Row 5 → 9

السلسلة

1 3 5 7 9

قانونها

2 * i - 1

## Diamond


    *
   ***
  *****
 *******
*********
 *******
  *****
   ***
    *
```javascript
    // Upper Part
for (let i = 1; i <= 5; i++) {

    let pattern = "";

    for (let j = 1; j <= 5 - i; j++) {
        pattern += " ";
    }

    for (let j = 1; j <= i * 2 - 1; j++) {
        pattern += "*";
    }

    console.log(pattern);
}

// Lower Part
for (let i = 4; i >= 1; i--) {

    let pattern = "";

    for (let j = 1; j <= 5 - i; j++) {
        pattern += " ";
    }

    for (let j = 1; j <= i * 2 - 1; j++) {
        pattern += "*";
    }

    console.log(pattern);
}
```



الفكرة

قسم الشكل إلى جزئين

Upper

*

***

*****

*******
*********

Lower

*******
*****

***
*

## Hollow Square

*****
*   *
*   *
*   *
*****

```javascript
for (let i = 1; i <= 5; i++) {

    let pattern = "";

    for (let j = 1; j <= 5; j++) {

        if (
            i === 1 ||
            i === 5 ||
            j === 1 ||
            j === 5
        ) {
            pattern += "*";
        } else {
            pattern += " ";
        }

    }

    console.log(pattern);
}
```
التفكير

كل عنصر داخل المربع له إحداثيات

(i, j)

مثلاً

(1,1)
(1,2)
(1,3)


لو الخانة على الحدود\

Top

Bottom

Left

Right

اطبع نجمة

يعني

i == 1

أو

i == n

أو

j == 1

أو

j == n

## Floyd's Triangle


```javascript

let number = 1;

for (let i = 1; i <= 5; i++) {

    let pattern = "";

    for (let j = 1; j <= i; j++) {

        pattern += number + " ";
        number++;

    }

    console.log(pattern);
}
```

الفكرة

بدلاً من النجوم يوجد متغير اسمه

number

كل مرة يطبع

ثم يزيد


number++;

الطريقة الذهبية لحل أي Pattern

قبل ما تكتب أي كود، اسأل نفسك 4 أسئلة:

كام صف؟ (Outer Loop)
كل صف فيه كام عمود؟ (Inner Loop)
إيه اللي هيتطبع؟ (*، رقم، حرف، أو Space)
هل عدد الـ Spaces أو الـ Stars له قانون؟ مثل:
n - i
i
2 * i - 1
n - i + 1


# Multiplication Tables

## Table of One Number

Print the multiplication table of a specific number.

### Syntax

```javascript
let number = 5;

for (let i = 1; i <= 10; i++) {
    console.log(`${number} x ${i} = ${number * i}`);
}
```

---

## Output

```text
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

---

> **Note**
>
> - Outer loop controls the multiplier.
> - `number * i` calculates the result.


## Multiplication Tables (1 → 10)

Print all multiplication tables from 1 to 10.

### Code

```javascript
for (let i = 1; i <= 10; i++) {

    console.log(`Table of ${i}`);

    for (let j = 1; j <= 10; j++) {
        console.log(`${i} x ${j} = ${i * j}`);
    }

    console.log("----------------");
}
```

التفكير

Outer Loop
↓

1
2
3
...
10

كل رقم يمثل جدول جديد.


Inner Loop

1
2
3
...
10

## Even Numbers Table

Print only even multiplication tables.

### Code

```javascript
for (let i = 2; i <= 10; i += 2) {

    console.log(`Table of ${i}`);

    for (let j = 1; j <= 10; j++) {
        console.log(`${i} x ${j} = ${i * j}`);
    }

    console.log("----------------");
}
```


## Odd Numbers Table

Print only odd multiplication tables.

### Code

```javascript
for (let i = 1; i <= 10; i += 2) {

    console.log(`Table of ${i}`);

    for (let j = 1; j <= 10; j++) {
        console.log(`${i} x ${j} = ${i * j}`);
    }

    console.log("----------------");
}
```


## Reverse Table

Print a multiplication table in reverse order.

### Code

```javascript
let number = 7;

for (let i = 10; i >= 1; i--) {
    console.log(`${number} x ${i} = ${number * i}`);
}
```



اطبع الجدول بالشكل ده
1 x 1 = 1
2 x 1 = 2
3 x 1 = 3
...
10 x 1 = 10

1 x 2 = 2
2 x 2 = 4
...

```javascript
for (let j = 1; j <= 10; j++) {

    for (let i = 1; i <= 10; i++) {
        console.log(`${i} x ${j} = ${i * j}`);
    }

    console.log("----------------");
}
```

اطبع الجدول بدون استخدام Template Literals.

```javascript
console.log(number + " x " + i + " = " + (number * i));
```

Challenge 3

اطبع الجداول من 10 إلى 1.

```javascript
for (let i = 10; i >= 1; i--) {

    console.log(`Table of ${i}`);

    for (let j = 10; j >= 1; j--) {
        console.log(`${i} x ${j} = ${i * j}`);
    }

    console.log("----------------");
}
```

# Loop Problems


## Problem 1 - Sum of Numbers

Find the sum from `1` to `100`.

### Example

```text
5050
```

### Solution

```javascript
let sum = 0;

for (let i = 1; i <= 100; i++) {
    sum += i;
}

console.log(sum);
```


## Problem 2 - Factorial

Find the factorial of a number.

### Example

```text
5! = 120
```

### Solution

```javascript
let number = 5;
let factorial = 1;

for (let i = 1; i <= number; i++) {
    factorial *= i;
}

console.log(factorial);
```

## Problem 3 - Count Digits

Count the number of digits in a number.

### Example

```text
12345

Output:
5
```

### Solution

```javascript
let number = 12345;
let count = 0;

while (number > 0) {
    count++;
    number = Math.floor(number / 10);
}

console.log(count);
```



## Problem 4 - Reverse Number

Reverse a number.

### Example

```text
12345

Output

54321
```

### Solution

```javascript
let number = 12345;
let reverse = 0;

while (number > 0) {

    let digit = number % 10;

    reverse = reverse * 10 + digit;

    number = Math.floor(number / 10);
}

console.log(reverse);
```


## Problem 5 - Sum of Digits

Find the sum of all digits.

### Example

```text
12345

Output

15
```

### Solution

```javascript
let number = 12345;
let sum = 0;

while (number > 0) {

    sum += number % 10;

    number = Math.floor(number / 10);
}

console.log(sum);
```

## Problem 6 - Palindrome Number

Check if a number is palindrome.

### Example

```text
121

Output

Palindrome
```

### Solution

```javascript
let number = 121;

let original = number;

let reverse = 0;

while (number > 0) {

    let digit = number % 10;

    reverse = reverse * 10 + digit;

    number = Math.floor(number / 10);
}

if (original === reverse) {
    console.log("Palindrome");
} else {
    console.log("Not Palindrome");
}
```


## Problem 7 - Prime Number

Check if a number is prime.

### Example

```text
17

Output

Prime
```

### Solution

```javascript
let number = 17;
let isPrime = true;

for (let i = 2; i < number; i++) {

    if (number % i === 0) {
        isPrime = false;
        break;
    }

}

console.log(isPrime ? "Prime" : "Not Prime");
```

## Problem 8 - Fibonacci Series

Print Fibonacci numbers.

### Output

```text
0
1
1
2
3
5
8
13
21
34
```

### Solution

```javascript
let first = 0;
let second = 1;

console.log(first);
console.log(second);

for (let i = 3; i <= 10; i++) {

    let next = first + second;

    console.log(next);

    first = second;
    second = next;
}
```



## Problem 9 - Armstrong Number

Check if a number is Armstrong.

### Example

```text
153

Output

Armstrong
```

### Solution

```javascript
let number = 153;

let original = number;

let sum = 0;

while (number > 0) {

    let digit = number % 10;

    sum += digit ** 3;

    number = Math.floor(number / 10);
}

console.log(sum === original ? "Armstrong" : "Not Armstrong");
```



# 07 - Functions

## Function Declaration

A function is a reusable block of code.

### Syntax

```javascript
function functionName() {
    // code
}
```

---

## Practice 1

```javascript
function sayHello() {
    console.log("Hello");
}

sayHello();
```


## Function Parameters

Parameters are variables passed to a function.

### Syntax

```javascript
function functionName(parameter1, parameter2) {
    // code
}
```

---

## Practice 1

```javascript
function greet(name) {
    console.log("Hello " + name);
}

greet("Ali");
```


## Function Arguments

Arguments are the values passed when calling a function.

### Example

```javascript
function add(a, b) {
    console.log(a + b);
}

add(5, 3);
```

> **Note**
>
> - `a` and `b` → Parameters
> - `5` and `3` → Arguments


## Return Statement

Returns a value from a function.

### Syntax

```javascript
function functionName() {
    return value;
}
```

---

## Practice 1

```javascript
function add(a, b) {
    return a + b;
}

let result = add(5, 3);

console.log(result);
```


## Default Parameters

Assign default values to parameters.

### Practice 1

```javascript
function greet(name = "Guest") {
    console.log("Hello " + name);
}

greet();
greet("Ahmed");
```


## Function Expression

Store a function inside a variable.

### Syntax

```javascript
const functionName = function () {
    // code
};
```

---

## Practice 1

```javascript
const sayHello = function () {
    console.log("Hello");
};

sayHello();
```


## Arrow Function

A shorter way to write functions.

### Syntax

```javascript
const functionName = () => {
    // code
};
```

---

## Practice 1

```javascript
const sayHello = () => {
    console.log("Hello");
};

sayHello();
```

---

## Practice 2

```javascript
const add = (a, b) => a + b;

console.log(add(5, 3));
```

## Scope

Scope determines where variables are accessible.

### Practice 1

```javascript
let x = 10;

function test() {

    let y = 20;

    console.log(x);
    console.log(y);
}

test();
```

---

> **Note**
>
> - Variables declared inside a function cannot be accessed outside it.

## Local vs Global Variables

### Practice

```javascript
let globalVar = "Global";

function test() {

    let localVar = "Local";

    console.log(globalVar);
    console.log(localVar);

}

test();

console.log(globalVar);
// console.log(localVar); // Error
```

## Anonymous Function

A function without a name.

### Practice

```javascript
const message = function () {
    console.log("Hello");
};

message();
```

## Callback Function

A function passed as an argument to another function.

### Practice

```javascript
function greet(name, callback) {

    console.log("Hello " + name);

    callback();

}

function done() {
    console.log("Welcome");
}

greet("Ali", done);
```


## Practice Problems

### Problem 1

Create a function that returns the square of a number.

```javascript
function square(number) {
    return number * number;
}

console.log(square(5));
```

---

### Problem 2

Create a function to check if a number is even.

```javascript
function isEven(number) {
    return number % 2 === 0;
}

console.log(isEven(8));
```

---

### Problem 3

Return the largest of two numbers.

```javascript
function max(a, b) {

    if (a > b) {
        return a;
    }

    return b;
}

console.log(max(10, 20));
```

---

### Problem 4

Reverse a string.

```javascript
function reverse(text) {

    let result = "";

    for (let i = text.length - 1; i >= 0; i--) {
        result += text[i];
    }

    return result;
}

console.log(reverse("JavaScript"));
```

---

### Problem 5

Count vowels.

```javascript
function countVowels(text) {

    let count = 0;

    for (let i = 0; i < text.length; i++) {

        if ("aeiouAEIOU".includes(text[i])) {
            count++;
        }

    }

    return count;
}

console.log(countVowels("JavaScript"));
```




# 08 - Arrays



## Array

An array is used to store multiple values in a single variable.

### Syntax

```javascript
let fruits = ["Apple", "Banana", "Orange"];
```

---

## Practice 1

```javascript
let numbers = [10, 20, 30, 40];

console.log(numbers);
```

## Access Array Elements

Access elements using their index.

### Syntax

```javascript
array[index]
```

---

## Practice 1

```javascript
let fruits = ["Apple", "Banana", "Orange"];

console.log(fruits[0]);
console.log(fruits[2]);
```

---

> **Note**
>
> - Array index starts from `0`.


## Update Elements

Change the value of an element.

### Practice 1

```javascript
let fruits = ["Apple", "Banana", "Orange"];

fruits[1] = "Mango";

console.log(fruits);
```


## Update Elements

Change the value of an element.

### Practice 1

```javascript
let fruits = ["Apple", "Banana", "Orange"];

fruits[1] = "Mango";

console.log(fruits);
```


## Add Elements

### push()

Adds elements to the end.

```javascript
let numbers = [1, 2, 3];

numbers.push(4);

console.log(numbers);
```

---

### unshift()

Adds elements to the beginning.

```javascript
let numbers = [1, 2, 3];

numbers.unshift(0);

console.log(numbers);
```



## Remove Elements

### pop()

Removes the last element.

```javascript
let numbers = [1, 2, 3];

numbers.pop();

console.log(numbers);
```

---

### shift()

Removes the first element.

```javascript
let numbers = [1, 2, 3];

numbers.shift();

console.log(numbers);
```


## splice()

Add, remove, or replace elements.

### Syntax

```javascript
array.splice(start, deleteCount, items)
```

---

## Practice 1

```javascript
let numbers = [10, 20, 30, 40];

numbers.splice(1, 2);

console.log(numbers);
```

---

## Practice 2

```javascript
let numbers = [10, 20, 30];

numbers.splice(1, 0, 15);

console.log(numbers);
```



## slice()

Returns a portion of an array.

### Practice

```javascript
let numbers = [10, 20, 30, 40, 50];

console.log(numbers.slice(1, 4));
```


## indexOf()

Returns the first index of an element.

```javascript
let fruits = ["Apple", "Banana", "Orange"];

console.log(fruits.indexOf("Banana"));
```

## includes()

Checks if an element exists.

```javascript
let fruits = ["Apple", "Banana", "Orange"];

console.log(fruits.includes("Apple"));
```

## reverse()

Reverses the array.

```javascript
let numbers = [1, 2, 3];

numbers.reverse();

console.log(numbers);
```





## sort()

Sorts array elements.

```javascript
let fruits = ["Orange", "Apple", "Banana"];

fruits.sort();

console.log(fruits);
```

---

> **Note**
>
> `sort()` sorts strings correctly, but numbers need a compare function.



## Loop Through Arrays

### for Loop

```javascript
let numbers = [10, 20, 30];

for (let i = 0; i < numbers.length; i++) {
    console.log(numbers[i]);
}
```

---

### for...of

```javascript
let numbers = [10, 20, 30];

for (let number of numbers) {
    console.log(number);
}
```


## Array Destructuring

Extract values into variables.

```javascript
let numbers = [10, 20, 30];

let [a, b, c] = numbers;

console.log(a);
console.log(b);
console.log(c);
```




## Spread Operator

Copy or merge arrays.

```javascript
let arr1 = [1, 2];
let arr2 = [3, 4];

let result = [...arr1, ...arr2];

console.log(result);
```




## Practice Problems

### Problem 1

Find the largest number.

```javascript
let numbers = [10, 30, 5, 50];

let max = numbers[0];

for (let number of numbers) {

    if (number > max) {
        max = number;
    }

}

console.log(max);
```

---

### Problem 2

Find the smallest number.

```javascript
let numbers = [10, 30, 5, 50];

let min = numbers[0];

for (let number of numbers) {

    if (number < min) {
        min = number;
    }

}

console.log(min);
```

---

### Problem 3

Calculate the sum.

```javascript
let numbers = [10, 20, 30, 40];

let sum = 0;

for (let number of numbers) {
    sum += number;
}

console.log(sum);
```

---

### Problem 4

Calculate the average.

```javascript
let numbers = [10, 20, 30, 40];

let sum = 0;

for (let number of numbers) {
    sum += number;
}

console.log(sum / numbers.length);
```

---

### Problem 5

Reverse an array.

```javascript
let numbers = [1, 2, 3, 4];

let reversed = [];

for (let i = numbers.length - 1; i >= 0; i--) {
    reversed.push(numbers[i]);
}

console.log(reversed);
```


# 09 - Math

## Math Object

Provides mathematical constants and functions.

### Syntax

```javascript
Math.method()
```


## Math Constants

| Constant | Description | Example |
|----------|-------------|---------|
| `Math.PI` | Pi (π) | `Math.PI` |
| `Math.E` | Euler's number | `Math.E` |
| `Math.SQRT2` | Square root of 2 | `Math.SQRT2` |




## Math.abs()

Returns the absolute value.

### Practice

```javascript
console.log(Math.abs(-10));
console.log(Math.abs(5));
```

**Output**

```text
10
5
```


## Math.round()

Rounds to the nearest integer.

### Practice

```javascript
console.log(Math.round(4.4));
console.log(Math.round(4.5));
```

**Output**

```text
4
5
```






## Math.floor()

Rounds down.

### Practice

```javascript
console.log(Math.floor(4.9));
console.log(Math.floor(8.1));
```

**Output**

```text
4
8
```


## Math.ceil()

Rounds up.

### Practice

```javascript
console.log(Math.ceil(4.1));
console.log(Math.ceil(7.2));
```

**Output**

```text
5
8
```



## Math.trunc()

Removes the decimal part.

### Practice

```javascript
console.log(Math.trunc(5.99));
console.log(Math.trunc(-5.99));
```

**Output**

```text
5
-5
```



## Math.max()

Returns the largest value.

### Practice

```javascript
console.log(Math.max(10, 50, 20, 8));
```

**Output**

```text
50
```





## Math.min()

Returns the smallest value.

### Practice

```javascript
console.log(Math.min(10, 50, 20, 8));
```

**Output**

```text
8
```



## Math.pow()

Raises a number to a power.

### Practice

```javascript
console.log(Math.pow(2, 3));
```

**Output**

```text
8
```




## Exponent Operator (**)

Modern alternative to `Math.pow()`.

### Practice

```javascript
console.log(2 ** 3);
```

**Output**

```text
8
```




## Math.sqrt()

Returns the square root.

### Practice

```javascript
console.log(Math.sqrt(25));
```

**Output**

```text
5
```



## Math.cbrt()

Returns the cube root.

### Practice

```javascript
console.log(Math.cbrt(27));
```

**Output**

```text
3
```




## Math.random()

Returns a random number between `0` and `1`.

### Practice

```javascript
console.log(Math.random());
```



## Random Integer

Generate a random integer from `1` to `10`.

### Practice

```javascript
let random = Math.floor(Math.random() * 10) + 1;

console.log(random);
```


## Math.sign()

Returns the sign of a number.

### Practice

```javascript
console.log(Math.sign(-10));
console.log(Math.sign(10));
console.log(Math.sign(0));
```

**Output**

```text
-1
1
0
```


## Math.hypot()

Returns the square root of the sum of squares.

### Practice

```javascript
console.log(Math.hypot(3, 4));
```

**Output**

```text
5
```



## Practice Problems

### Problem 1

Generate a random number from `1` to `100`.

```javascript
let random = Math.floor(Math.random() * 100) + 1;

console.log(random);
```

---

### Problem 2

Round a price.

```javascript
let price = 99.75;

console.log(Math.floor(price));
console.log(Math.ceil(price));
console.log(Math.round(price));
```

---

### Problem 3

Find the largest number.

```javascript
let numbers = [10, 20, 5, 40];

console.log(Math.max(...numbers));
```

---

### Problem 4

Find the smallest number.

```javascript
let numbers = [10, 20, 5, 40];

console.log(Math.min(...numbers));
```

---

### Problem 5

Calculate the distance between two points.

```javascript
let x = 3;
let y = 4;

console.log(Math.hypot(x, y));
```