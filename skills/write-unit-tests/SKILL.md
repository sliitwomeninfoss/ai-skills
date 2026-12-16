---
name: write-unit-tests
description: Add focused unit tests for an existing function or module using the project's current test setup. Use when code has missing or weak tests and someone asks for test coverage.
---

# Write Unit Tests

---

## What This Skill Does

Adds unit tests for a specific function or module that already exists. It reads the code to understand what it should do, then writes tests for normal cases, edge cases, and error cases using the test framework and style the project already uses. It does not change the code being tested. If a test reveals a bug, it reports the bug instead of fixing it.

---

## When to Use It

**Use it when:**

- Someone asks for tests for a specific function, file, or module.
- Code is about to be changed and needs tests first, so the change can be checked safely.
- A bug was fixed and needs a test so it does not come back.

**Do not use it when:**

- The project has no test setup at all. Ask how the team wants tests set up first.
- The person wants end-to-end or UI tests that drive the whole app. That is a different kind of testing.
- The code is about to be deleted or rewritten.

**Before you start, you need:**

- The name of the function, file, or module to test.
- To know how the project runs its tests (check its README, or ask).

---

## How to Do It (Step-by-Step)

1. **Read the code to be tested.** Note what goes in, what comes out, and what can go wrong.
   Check: You can describe in one or two sentences what the code should do.

2. **Look at the existing tests.** Find where the project keeps tests, which framework it uses, and how test files are named.
   Check: You can name the folder, framework, and file naming pattern you will follow.

3. **Run the existing tests.** Run them before adding anything.
   Check: You know which tests pass now. If any already fail, note them and ask before continuing.

4. **List the cases to test.** Write a short list: normal inputs, edge cases (empty, zero, very large, missing values), and error cases.
   Check: Each case has a clear expected result.

5. **Write the tests.** Add one test per case in a new or existing test file, following the project's naming and style. Give each test a name that says what it checks.
   Check: Someone could understand each test from its name alone.

6. **Run the tests.** Run the full test suite, not just the new tests.
   Check: All new tests pass, and no existing test started failing.

7. **Report what you found.** Share the list of cases covered. If a test showed the code does something unexpected, describe it and ask how to proceed instead of changing the code.
   Check: The person knows what is now tested and whether any problems were found.

**Done when:**

- Every case on your list has a passing test.
- The full test suite passes, or any problems are clearly reported.
- No code outside the test files was changed.

---

## Rules

| Always | Never |
|---|---|
| Use the project's existing test framework | Add a new test library without asking |
| Follow the existing file names and style | Change the code being tested |
| Test one behavior per test | Write tests that only pass because of the current bug |
| Run the full test suite before finishing | Delete or skip existing tests |
| Report anything unexpected | Hide a failing test |

**Stop and ask if:** existing tests already fail, the expected behavior of the code is unclear, the code depends on outside services that are hard to test, or a test shows what looks like a bug.

---

## Example

**Input:**

```text
Please add tests for applyDiscount in src/pricing.js.

function applyDiscount(price, percent) {
  if (percent < 0 || percent > 100) throw new Error("Invalid percent");
  return price - (price * percent) / 100;
}
```

**Steps taken:**

1. Read the code: it reduces a price by a percentage and rejects percentages below 0 or above 100.
2. Found existing tests in `tests/`, named like `cart.test.js`, using the project's current framework.
3. Ran the existing tests: all passed.
4. Listed cases: normal discount, 0 percent, 100 percent, price of 0, negative percent, percent over 100.
5. Wrote six tests in `tests/pricing.test.js`.
6. Ran the full suite: all tests passed.
7. Reported the cases covered; no unexpected behavior found.

**Result:**

```text
tests/pricing.test.js

applyDiscount
  - takes 20 percent off 50 to give 40
  - returns the full price when the discount is 0 percent
  - returns 0 when the discount is 100 percent
  - returns 0 when the price is 0
  - throws an error when the percent is negative
  - throws an error when the percent is over 100

6 new tests, all passing. No existing tests affected.
```
