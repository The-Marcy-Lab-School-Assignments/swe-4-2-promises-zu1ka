# Short Response Questions

## Question 1: Promise States

What are the three states of a Promise? For each state, explain what it represents and which Promise method (`.then()` or `.catch()`) is used to handle it.

**Your Answer:**
A Promise can be in one of three states: pending, fulfilled, or rejected.

Pending: the promise is still in progress and hasn’t finished yet.
Fulfilled: the promise completed successfully; you handle it with .then().
Rejected: the promise failed with an error; you handle it with .catch().

## Question 2: Callback Hell vs. Promise Chaining

Explain why deeply nested callbacks (callback hell) are problematic, and describe how Promise chaining with `.then()` solves this problem.

**Your Answer:**
Deeply nested callbacks, or callback hell, are a problem because the code gets really messy, hard to read, and hard to fix. Each new callback goes inside the previous one, making a pyramid shape, and it’s easy to make mistakes.
Using Promise chaining with .then() fixes this by letting you handle each step one after another in a straight line. The code stays flat, easier to read, and you can catch errors in one place with .catch().

## Question 3: Error Handling with `.catch()`

If you have a chain of three `.then()` calls followed by a single `.catch()`, and the second `.then()` throws an error, what happens? Why is this behavior useful?

**Your Answer:**

If the second .then() in the chain throws an error, the promise immediately skips the remaining .then() calls and goes straight to the .catch().
This is useful because it automatically propagates errors down the chain, so you don’t have to check for errors after every step. It makes asynchronous code safer and easier to manage, since all errors can be handled in one place.
