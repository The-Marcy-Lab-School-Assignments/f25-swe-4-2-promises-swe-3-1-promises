# Short Response Questions

## Question 1: Promise States

What are the three states of a Promise? For each state, explain what it represents and which Promise method (`.then()` or `.catch()`) is used to handle it.

**Your Answer:**

The three states of a `promise` are `resolved`, `pending`, and `rejected`. Resolved indicates a success, pending indicates that it's still in progress, and rejected indicates failure or an error. `.then` is for resolved, `.catch` is for rejected.

## Question 2: Callback Hell vs. Promise Chaining

Explain why deeply nested callbacks (callback hell) are problematic, and describe how Promise chaining with `.then()` solves this problem.

**Your Answer:**

Callback hell is problematic because you're nesting callbacks over and over again to read each file over and over leading to unreadability and unmaintability, this makes the code hard to debug and update.

Promise chaning with `.then` solves this problem because all promises can follow one error catch (reducing repetition), and allowing us to chain .then on top of the resolve value of the promise that comes before. This makes it more readable, maintable, and less repetive.

## Question 3: Error Handling with `.catch()`

If you have a chain of three `.then()` calls followed by a single `.catch()`, and the second `.then()` throws an error, what happens? Why is this behavior useful?

**Your Answer:**

The console will throw an error because when using promise chaining, when any of the promises end with a status of `rejected`, it'll refer to the `.catch` (which receives the error) immediately and skip any future .then after the rejected one. This is useful in preventing repetition (.catch/error handler for every time a promise can't be resolved).
