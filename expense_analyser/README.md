# Expense Analyser

A Node.js script that reads expenses.txt and reports the total spent, big expenses, category totals, and a budget tracker.

Run it with: `npm install` then `node analyser.js`

## Answers

**1. Warmup.js**
I predicted `undefined`, `99 1`, `3` and `true false`, and that is what it printed. The first line prints `undefined` because `var a` is hoisted to the top, so the variable exists but the value 5 is not assigned yet. In Part B, `console.log(b)` gives a ReferenceError ("Cannot access 'b' before initialization") because `let` variables are in the temporal dead zone until their declaration line runs.

**2. Loop finished vs Async read finished**
`fs.readFile` does not block. Node hands the reading job to the background (libuv and the operating system), and my main code keeps running, so the loop finishes first. When the file is ready, the callback is queued and runs only after the main code is done. So the reading was done in the background, not by my loop.

**3. How tracker remembers spent**
It is a closure. The inner function was created inside `createBudgetTracker`, so it keeps a reference to `spent` even after the outer function has returned. Every call to `tracker` updates the same `spent` variable.

**4. ^ and package-lock.json**
The `^` in front of the lodash version means npm may install newer minor and patch versions (for example 4.18.x or 4.19.0) but not a new major version, which could break things. `package-lock.json` is created to save the exact versions that were installed, so everyone who runs `npm install` gets the same versions.