---
title: "JavaScript Promises — Complete Guide"
description: "Understand asynchronous JavaScript, why Promises exist, how they work, and how to use them."
---

# JavaScript Promises — Complete Guide

> **The goal:** Understand what problem Promises solve, why JavaScript needs them, how they work internally, and how to use them in real-world applications.

## 1. The Problem: Why Do We Need Promises?

Before understanding Promises, we need to understand something important about JavaScript.

JavaScript executes synchronous code one operation at a time on its main thread.

Consider:

```javascript
console.log("First");
console.log("Second");
console.log("Third");
```

Output:

```text
First
Second
Third
```

Everything works in order.

But what happens when we need to perform an operation that takes time?

For example:

- Fetching data from an API.
- Reading a file.
- Querying a database.
- Waiting for a timer.
- Communicating with a server.

These operations are asynchronous.

### Example: Fetching data

Imagine requesting user information from a server.

```javascript
console.log("Starting request...");

const user = fetchUserFromServer();

console.log(user);

console.log("Request completed.");
```

The problem is that the server might take 2 seconds to respond.

JavaScript shouldn't freeze the entire application while waiting for the server.

Instead, it allows other code to execute while the asynchronous operation is in progress.

But how do we get the result when it eventually arrives?

This is where Promises come in.

## 2. The Old Solution: Callbacks

Before Promises became widely available, developers commonly used callbacks.

A callback is simply a function passed to another function so that it can be executed later.

Example:

```javascript
function getUser(callback) {
    setTimeout(() => {
        const user = {
            id: 1,
            name: "John"
        };

        callback(user);
    }, 2000);
}

getUser((user) => {
    console.log(user);
});
```

Output after approximately 2 seconds:

```javascript
{
    id: 1,
    name: "John"
}
```

### How does this work?

1. We call `getUser()`.
2. We pass a function as an argument.
3. `getUser()` starts an asynchronous operation.
4. After 2 seconds, it executes our callback.
5. The callback receives the user.

This works, but it can become difficult to manage.

### The Callback Hell Problem

Imagine we need to:

1. Get a user.
2. Get that user's orders.
3. Get the details of the first order.
4. Process the payment.
5. Send a confirmation email.

With callbacks, code can become deeply nested:

```javascript
getUser((user) => {
    getOrders(user.id, (orders) => {
        getOrderDetails(orders[0].id, (details) => {
            processPayment(details, (payment) => {
                sendEmail(payment, (result) => {
                    console.log(result);
                });
            });
        });
    });
});
```

This is commonly called **Callback Hell** or the Pyramid of Doom.

Problems include:

- Difficult to read.
- Difficult to maintain.
- Difficult to handle errors.
- Difficult to manage multiple asynchronous operations.

We needed a better approach.

## 3. What Is a Promise?

A Promise is a JavaScript object that represents the eventual completion or failure of an asynchronous operation.

In simple words:

**A Promise is a placeholder for a value that might become available in the future.**

For example:

Imagine ordering food.

When you place an order:

- You don't have the food immediately.
- Your order is being prepared.
- Eventually, the food arrives.
- Or something goes wrong with the order.

A Promise works similarly.

It represents an operation that hasn't necessarily finished yet.

### The Three States of a Promise

Every Promise has three possible states:

| State | Meaning |
|---|---|
| Pending | Operation is still in progress. |
| Fulfilled | Operation completed successfully. |
| Rejected | Operation failed. |

Important:

A Promise starts as pending and eventually settles as either fulfilled or rejected.

Once settled, its state cannot change again.

```text
             PENDING
                |
         ----------------
         |              |
      SUCCESS         FAILURE
         |              |
      FULFILLED       REJECTED
```

## 4. Creating Your First Promise

JavaScript provides a built-in `Promise` constructor.

Syntax:

```javascript
const promise = new Promise((resolve, reject) => {
    // Asynchronous operation
});
```

The constructor receives an executor function with two parameters:

- `resolve`: Call this when the operation succeeds.
- `reject`: Call this when the operation fails.

Let's create a simple Promise.

```javascript
const promise = new Promise((resolve, reject) => {
    const success = true;

    if (success) {
        resolve("Operation successful!");
    } else {
        reject("Something went wrong!");
    }
});
```

Here:

- `new Promise()` creates a Promise.
- `resolve()` fulfills the Promise.
- `reject()` rejects the Promise.

Notice that creating a Promise does not automatically make an operation asynchronous.

The executor function runs immediately. The asynchronous behavior comes from operations such as timers, network requests, and other asynchronous APIs.

## 5. Consuming a Promise with .then()

Creating a Promise is only half the story.

We also need to consume its result.

We use `.then()`.

```javascript
promise.then((result) => {
    console.log(result);
});
```

Output:

```text
Operation successful!
```

The `.then()` method executes its callback when the Promise fulfills.

### Example with setTimeout()

Let's simulate an API request.

```javascript
function getUser() {
    return new Promise((resolve, reject) => {

        setTimeout(() => {
            const user = {
                id: 1,
                name: "John"
            };

            resolve(user);

        }, 2000);

    });
}

getUser().then((user) => {
    console.log(user);
});
```

Output after approximately 2 seconds:

```javascript
{
    id: 1,
    name: "John"
}
```

The important thing is that `getUser()` returns a Promise immediately.

The actual result becomes available later.

## 6. Handling Errors with .catch()

What happens when a Promise fails?

We use `.catch()`.

```javascript
const promise = new Promise((resolve, reject) => {
    reject("Something went wrong!");
});

promise
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error);
    });
```

Output:

```text
Something went wrong!
```

`.catch()` handles Promise rejections.

### Real-world example

```javascript
function getUser() {
    return new Promise((resolve, reject) => {

        const success = false;

        setTimeout(() => {
            if (success) {
                resolve({
                    id: 1,
                    name: "John"
                });
            } else {
                reject("Unable to fetch user");
            }
        }, 1000);

    });
}

getUser()
    .then((user) => {
        console.log(user);
    })
    .catch((error) => {
        console.error(error);
    });
```

## 7. Cleaning Up with .finally()

Sometimes we need to execute code regardless of whether an operation succeeds or fails.

For this, JavaScript provides `.finally()`.

```javascript
getUser()
    .then((user) => {
        console.log(user);
    })
    .catch((error) => {
        console.error(error);
    })
    .finally(() => {
        console.log("Request finished.");
    });
```

Common use cases:

- Hiding loading indicators.
- Cleaning up temporary resources.
- Resetting request-related UI state.

`.finally()` doesn't receive the fulfillment value or rejection reason as its argument.

## 8. Promise Chaining

One of the biggest advantages of Promises is chaining.

Remember callback hell?

Promises help us write asynchronous operations in a more readable sequence.

Example:

```javascript
getUser()
    .then((user) => {
        return getOrders(user.id);
    })
    .then((orders) => {
        return getOrderDetails(orders[0].id);
    })
    .then((details) => {
        return processPayment(details);
    })
    .then((payment) => {
        console.log("Payment successful:", payment);
    })
    .catch((error) => {
        console.error(error);
    });
```

### Why does chaining work?

Because `.then()` returns a new Promise.

This is extremely important.

Consider:

```javascript
Promise.resolve(10)
    .then((number) => {
        return number * 2;
    })
    .then((number) => {
        return number + 5;
    })
    .then((result) => {
        console.log(result);
    });
```

Output:

```text
25
```

The execution is:

```text
Promise resolves with 10
        |
        v
Multiply by 2
        |
        v
20
        |
        v
Add 5
        |
        v
25
```

Each `.then()` receives the previous handler's returned value.

If a handler returns another Promise, the next `.then()` waits for that Promise to settle.

**Important:** Returning a value from a `.then()` callback is different from simply creating a Promise inside the callback without returning it.

## 9. async and await

Modern JavaScript provides `async` and `await`.

They make Promise-based code easier to read.

Instead of chaining multiple `.then()` calls, we can write code that looks more like synchronous JavaScript.

### Without async/await

```javascript
function getData() {
    return fetch("https://jsonplaceholder.typicode.com/users")
        .then((response) => {
            return response.json();
        })
        .then((data) => {
            console.log(data);
        })
        .catch((error) => {
            console.error(error);
        });
}
```

### With async/await

```javascript
async function getData() {
    try {
        const response = await fetch(
            "https://jsonplaceholder.typicode.com/users"
        );

        const data = await response.json();

        console.log(data);

    } catch (error) {
        console.error(error);
    }
}
```

Much easier to read!

### What does async do?

When we write:

```javascript
async function getUser() {
    return {
        id: 1,
        name: "John"
    };
}
```

The function always returns a Promise.

Conceptually, it behaves like:

```javascript
function getUser() {
    return Promise.resolve({
        id: 1,
        name: "John"
    });
}
```

### What does await do?

`await` waits for a Promise to settle.

If fulfilled, it gives us the fulfillment value.

If rejected, it throws the rejection reason.

Example:

```javascript
async function example() {
    const result = await Promise.resolve("Hello");

    console.log(result);
}

example();
```

Output:

```text
Hello
```

Important:

`await` pauses the execution of the surrounding async function, not the entire JavaScript application.

Other JavaScript work can continue while it waits.

## 10. Promise Utility Methods

JavaScript provides several useful static Promise methods.

### Promise.resolve()

Creates an already-fulfilled Promise.

```javascript
Promise.resolve("Success")
    .then((result) => {
        console.log(result);
    });
```

### Promise.reject()

Creates an already-rejected Promise.

```javascript
Promise.reject("Failed")
    .catch((error) => {
        console.log(error);
    });
```

### Promise.all()

Runs multiple Promise-based operations concurrently and fulfills when all fulfill.

```javascript
const promise1 = Promise.resolve("User");
const promise2 = Promise.resolve("Orders");
const promise3 = Promise.resolve("Payments");

Promise.all([
    promise1,
    promise2,
    promise3
]).then((results) => {
    console.log(results);
});
```

Output:

```javascript
["User", "Orders", "Payments"]
```

If any input Promise rejects, `Promise.all()` rejects.

### Promise.allSettled()

Waits for every Promise to settle, regardless of success or failure.

```javascript
const promises = [
    Promise.resolve("Success"),
    Promise.reject("Failed"),
    Promise.resolve("Completed")
];

Promise.allSettled(promises)
    .then((results) => {
        console.log(results);
    });
```

It returns an array describing each Promise's outcome.

### Promise.race()

Settles with the outcome of the first input Promise to settle.

```javascript
const promise1 = new Promise((resolve) => {
    setTimeout(() => resolve("First"), 1000);
});

const promise2 = new Promise((resolve) => {
    setTimeout(() => resolve("Second"), 2000);
});

Promise.race([promise1, promise2])
    .then((result) => {
        console.log(result);
    });
```

Output:

```text
First
```

### Promise.any()

Fulfills with the first successfully fulfilled Promise.

```javascript
const promises = [
    Promise.reject("Failed 1"),
    Promise.resolve("Success"),
    Promise.reject("Failed 2")
];

Promise.any(promises)
    .then((result) => {
        console.log(result);
    });
```

Output:

```text
Success
```

If every input rejects, `Promise.any()` rejects with an `AggregateError`.

## 11. Understanding the Event Loop

To really understand Promises, you should understand the JavaScript event loop.

Consider:

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Timeout");
}, 0);

Promise.resolve().then(() => {
    console.log("Promise");
});

console.log("End");
```

Output:

```text
Start
End
Promise
Timeout
```

Why?

JavaScript has different queues for scheduling asynchronous callbacks.

For this example:

1. Synchronous code runs first.
2. Promise `.then()` callbacks are scheduled as microtasks.
3. `setTimeout()` callbacks are scheduled as tasks (often called macrotasks).
4. After the current synchronous execution finishes, JavaScript processes microtasks before moving to the next task.

This is why the Promise callback runs before the timer callback.

## 12. Real-World Example: Fetching API Data

Let's build a realistic example.

```javascript
async function fetchUsers() {

    try {

        console.log("Loading users...");

        const response = await fetch(
            "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
            throw new Error("HTTP error: " + response.status);
        }

        const users = await response.json();

        console.log("Users:", users);

    } catch (error) {

        console.error("Error:", error.message);

    } finally {

        console.log("Request completed.");

    }

}

fetchUsers();
```

### What happens here?

1. `fetch()` sends an HTTP request and returns a Promise.
2. `await` waits for the response.
3. `response.ok` checks whether the HTTP response has a successful status.
4. `response.json()` returns another Promise.
5. `await` extracts the parsed JSON data.
6. `catch` handles errors.
7. `finally` executes after the operation finishes.

Remember: `fetch()` does not automatically reject for HTTP error statuses such as 404 or 500. That's why we check `response.ok`.

## 13. Common Mistakes

### Mistake 1: Forgetting return

Incorrect:

```javascript
getUser()
    .then((user) => {
        getOrders(user.id);
    })
    .then((orders) => {
        console.log(orders);
    });
```

Correct:

```javascript
getUser()
    .then((user) => {
        return getOrders(user.id);
    })
    .then((orders) => {
        console.log(orders);
    });
```

### Mistake 2: Forgetting await

Incorrect:

```javascript
async function getUsers() {
    const users = fetch("/api/users");

    console.log(users);
}
```

Correct:

```javascript
async function getUsers() {
    const response = await fetch("/api/users");
    const users = await response.json();

    console.log(users);
}
```

### Mistake 3: Not handling errors

Incorrect:

```javascript
async function getUsers() {
    const response = await fetch("/api/users");
    const users = await response.json();

    return users;
}
```

Better:

```javascript
async function getUsers() {
    try {
        const response = await fetch("/api/users");

        if (!response.ok) {
            throw new Error("Request failed");
        }

        return await response.json();

    } catch (error) {
        console.error(error);
        throw error;
    }
}
```

### Mistake 4: Thinking await blocks JavaScript

Incorrect understanding:

"await freezes the entire application."

Correct understanding:

"`await` pauses the current async function while the Promise settles. Other JavaScript work can continue."

## 14. When Should You Use Promises?

Promises are useful whenever you need to work with asynchronous results.

Examples:

| Situation | Example |
|---|---|
| API requests | `fetch()` |
| Database operations | Database queries |
| File operations | Reading files asynchronously |
| Timers | `setTimeout()` wrapped in a Promise |
| Authentication | Waiting for authentication requests |
| Multiple requests | `Promise.all()` |

## 15. Final Mental Model

Think of a Promise as a future result.

```text
        Start Operation
               |
               v
          NEW PROMISE
               |
               v
            PENDING
               |
          +----+----+
          |         |
          v         v
       SUCCESS    FAILURE
          |         |
          v         v
       RESOLVE    REJECT
          |         |
          v         v
        .then()   .catch()
          |         |
          +----+----+
               |
               v
           .finally()
```

Remember these five concepts:

1. **Promise:** Represents the eventual result of an asynchronous operation.
2. **resolve:** Fulfills a Promise.
3. **reject:** Rejects a Promise.
4. **then/catch:** Handle fulfillment and rejection.
5. **async/await:** Provides cleaner syntax for working with Promises.

---

# 16. Practice Exercises

The best way to understand Promises is to write code yourself.

### Exercise 1: Create a Promise

Create a Promise that:

- Resolves with `"Learning JavaScript"` after 2 seconds.
- Uses `.then()` to print the result.

### Exercise 2: Handle Errors

Create a Promise that rejects with `"Something failed"`.

Handle it using `.catch()`.

### Exercise 3: Promise Chaining

Create a chain that:

1. Starts with the number `5`.
2. Multiplies it by `2`.
3. Adds `10`.
4. Divides the result by `2`.
5. Prints the final result.

### Exercise 4: async/await

Create an async function that:

1. Waits for a Promise.
2. Receives a value of `100`.
3. Multiplies it by `5`.
4. Prints the result.

### Exercise 5: Promise.all()

Create three Promises that resolve with:

```javascript
"HTML"
"CSS"
"JavaScript"
```

Use `Promise.all()` to print all three results.

---

# 17. What to Learn Next

After understanding Promises, learn these concepts in order:

1. JavaScript execution context.
2. Call Stack.
3. Web APIs.
4. Callback Queue and Microtask Queue.
5. Event Loop.
6. Promises in depth.
7. async/await.
8. Fetch API.
9. Error handling.
10. Concurrent asynchronous operations.

**The most important takeaway:**

Promises solve the problem of managing future results from asynchronous operations. They make asynchronous code easier to compose, read, and handle compared with deeply nested callbacks.

You don't need to memorize every method immediately. Focus on understanding how a Promise moves from pending to fulfilled or rejected, and how its result flows through `.then()`, `.catch()`, and `await`.
