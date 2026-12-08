# AI Usage Guidelines

## 1. Purpose

AI tools can improve productivity during software development, but their output should be used thoughtfully. They can support learning, debugging, testing and documentation, but they do not replace a developer's responsibility to understand, verify and take ownership of their work.

This document records the AI tools relevant to my role, the benefits and risks of using them, my personal approach to AI-assisted development, and a practical unit-testing experiment.

## 2. AI Tools Relevant to My Role

The following AI tools can be useful in a full-stack software development role:

| Tool | Potential uses |
|---|---|
| ChatGPT | Explaining unfamiliar code, debugging, brainstorming solutions, reviewing approaches, suggesting test cases and drafting technical documentation. |
| Google Gemini | Explaining technical concepts, helping with code, researching APIs and supporting applications that use Gemini models. |
| Google Antigravity | Assisting with multi-step development tasks, exploring codebases, making code changes and supporting development workflows. |
| GitHub Copilot | Providing code suggestions and completions, explaining code and helping write tests inside a development environment. |
| Claude | Reviewing code, explaining problems and generating test cases. I used Claude for the unit-testing experiment documented below. |

I currently use ChatGPT, Antigravity and Gemini. For the practical experiment in this issue, I used Claude to generate unit tests for a small JavaScript function.

## 3. Benefits and Risks of Using AI in a Professional Setting

### Benefits

- **Productivity:** AI can help with repetitive tasks, boilerplate code and initial drafts.
- **Debugging support:** It can suggest possible causes of errors and approaches to investigate.
- **Learning:** It can explain unfamiliar technologies, APIs and code in a more accessible way.
- **Testing:** It can suggest unit tests, edge cases and invalid inputs that may otherwise be overlooked.
- **Documentation:** It can help organise technical explanations and documentation.
- **Brainstorming:** It can suggest alternative approaches that can then be evaluated.

### Risks

- **Incorrect output:** AI can generate code or explanations that look convincing but are wrong.
- **Security issues:** Generated code may contain vulnerabilities or unsafe assumptions.
- **Data privacy:** Sharing confidential source code, credentials or user information with an external tool can expose sensitive information.
- **Over-reliance:** Copying generated code without understanding it can weaken problem-solving skills and make maintenance difficult.
- **Outdated information:** AI may suggest outdated APIs, packages or implementation patterns.
- **Hallucinations:** AI may invent functions, libraries, configuration options or references.

AI-generated output should therefore be treated as a suggestion that needs independent review and testing.

## 4. Information That Should Not Be Shared with AI Tools

I should not enter sensitive information into an AI tool unless the company has explicitly approved that tool and the relevant data use.

Examples include:

- Passwords, API keys, access tokens, private keys and recovery codes.
- Customer or user personal information.
- Confidential company source code or private repository contents.
- Internal documents, unreleased product plans and business information.
- Production database records, database dumps and unredacted logs.
- Security reports, infrastructure details and other sensitive configuration information.

Even when a tool offers privacy or data-control settings, that does not automatically mean the company permits its information to be shared with the tool. I should follow Focus Bear's internal AI and data-handling policies and ask for guidance when unsure.

## 5. Fact-Checking and Validating AI-Generated Content

Before using AI-generated code or information, I should:

1. **Read and understand it.** Make sure I can explain what the output does and why the suggested approach is appropriate.
2. **Check authoritative documentation.** Verify APIs, libraries, configuration and technical claims against official documentation.
3. **Run tests.** Use relevant unit, integration or manual tests instead of assuming the output works.
4. **Check edge cases.** Consider invalid inputs, boundary values, unexpected data and failure scenarios.
5. **Review security and privacy.** Look for exposed secrets, unsafe input handling, insecure queries and unnecessary data access.
6. **Review the final changes.** Inspect the diff and make sure I understand every change before committing or opening a pull request.

Passing tests is useful evidence, but it does not prove that code is secure or that every requirement has been met.

## 6. Personal Reflection

### 6.1 When should I use AI for assistance, and when should I rely on my own skills?

I think AI is useful when working with unfamiliar technologies, understanding existing codebases, debugging errors and exploring different approaches to solving a problem. However, I prefer to attempt solving problems myself first before turning to AI for assistance.

I believe developers should still be able to understand their code and make their own technical decisions. AI should be used as a tool to support development rather than replace a developer's understanding and problem-solving abilities.

### 6.2 How can I avoid over-reliance on AI while still benefiting from it?

I can avoid over-reliance on AI by attempting to solve problems independently before asking for assistance. When using AI, I should make sure I understand the suggested solution instead of blindly copying and pasting the generated code.

I can also cross-check suggestions against official documentation, run tests and experiment with the implementation myself. This allows me to benefit from AI while continuing to improve my own technical skills.

### 6.3 What steps will I take to ensure data privacy when using AI tools?

I will make sure never to share sensitive information such as API keys, passwords, access tokens or other credentials with AI tools. I will also avoid entering confidential company source code, internal documents or user information into external AI services unless explicitly permitted.

Additionally, I will review AI-generated output before using it and follow Focus Bear's internal guidelines regarding approved AI tools and data handling.

## 7. Practical Experiment: Using AI to Generate Unit Tests

### 7.1 Objective

I used AI to generate unit tests for a small JavaScript function called `calculateDiscountedTotal`. The purpose was to see whether AI could produce useful test cases and whether reviewing and running those tests could identify an error in the original implementation.

The experiment used a standalone example rather than Focus Bear's private source code.

### 7.2 Function requirements

The function calculates the final price after applying a discount. Its documented business rules were:

1. A discount applies when the subtotal is **at least 100**.
2. The discount percentage must be between 0 and 100, inclusive.
3. The final amount must be rounded to two decimal places.
4. Negative or invalid inputs must be rejected.

### 7.3 AI tool and approach

I used Claude to generate a comprehensive test suite. The prompt asked it to:

- Test normal inputs and expected outputs.
- Test edge cases and boundary conditions.
- Test invalid inputs, including negative numbers, `NaN` and `Infinity`.
- Test discount percentages of 0 and 100.
- Test decimal calculations and rounding.
- Use Node.js's built-in `node:test` and `node:assert/strict` modules.
- Derive expected results from the documented business rules rather than assuming the implementation was correct.

The generated test file initially imported `./discount.js`, which did not match the actual filename of my function. I changed the import to `./ai-unit-test-experiment.js` before running the tests.

### 7.4 Initial test results

The generated test suite contained 74 tests. With the original implementation, the result was:

| Result | Number |
|---|---:|
| Passed | 72 |
| Failed | 2 |
| Total | 74 |

Both failures concerned the boundary value where the subtotal was exactly 100:

| Test input | Expected result | Actual result |
|---|---:|---:|
| `calculateDiscountedTotal(100, 10)` | `90` | `100` |
| `calculateDiscountedTotal(100, 100)` | `0` | `100` |

These failures exposed a boundary-condition bug in the original function.

### 7.5 What the tests found

The original implementation used this condition:

```javascript
const qualifiesForDiscount = subtotal > 100;
```

However, the requirement said that discounts apply when the subtotal is **at least 100**. The comparison should therefore include 100.

I corrected the condition to:

```javascript
const qualifiesForDiscount = subtotal >= 100;
```

This was a small change, but it demonstrated why boundary-value tests are important. A function can appear to work for ordinary inputs while still failing at an important boundary.

### 7.6 Test results after the fix

After changing the comparison operator and running the test suite again, all 74 tests passed:

| Result | Number |
|---|---:|
| Passed | 74 |
| Failed | 0 |
| Total | 74 |

The test command was:

```bash
node --test ai-unit-test-experiment.test.js
```

### 7.7 Critical review of the AI-generated output

The experiment showed that AI was useful for generating a broad set of test cases, including normal inputs, invalid values, rounding behaviour and boundary conditions.

However, the generated output still needed review and adjustment:

- The initial import path did not match the actual JavaScript filename, so I had to correct it.
- I checked the expected results against the documented business rules rather than assuming the generated tests were correct.
- The two failing boundary tests helped identify a real error in the function.
- Some tests checked specific error types and messages. These went beyond the basic business rules and were useful additional checks of the implementation.

The most important lesson was that AI-generated tests can help reveal problems, but the developer still needs to understand the requirements, verify the expected results and investigate failures.

## 8. Best Practice I Will Follow at Focus Bear

**I will treat AI as an assistant, not as a replacement for my own understanding.**

Before using AI-generated code or suggestions, I will first try to understand and solve the problem myself. I will not share API keys, passwords, access tokens, confidential company code or user information with external AI tools unless the company explicitly permits it.

I will check generated output against official documentation, review the changes and run appropriate tests before using or committing them. I will also follow Focus Bear's internal policies on approved AI tools and data handling.

## 9. Self-Contained Experiment Code and Verification

The experiment is included in this document so that the reviewer can inspect the function and the generated tests without needing separate files.

### 9.1 JavaScript function — corrected final version

The following is the final version of `calculateDiscountedTotal` after fixing the boundary-condition bug:

```javascript
/**
 * Calculates the final price after applying a discount.
 *
 * Business rules:
 * 1. Discounts only apply when the subtotal is at least 100.
 * 2. Discount percentage must be between 0 and 100.
 * 3. The final amount must be rounded to 2 decimal places.
 * 4. Negative or invalid inputs must be rejected.
 *
 * @param {number} subtotal - Original order amount.
 * @param {number} discountPercent - Discount percentage.
 * @returns {number} Final discounted amount.
 */
function calculateDiscountedTotal(subtotal, discountPercent) {
  if (
    typeof subtotal !== "number" ||
    !Number.isFinite(subtotal) ||
    subtotal < 0
  ) {
    throw new TypeError("Subtotal must be a valid non-negative number.");
  }

  if (
    typeof discountPercent !== "number" ||
    !Number.isFinite(discountPercent) ||
    discountPercent < 0 ||
    discountPercent > 100
  ) {
    throw new RangeError("Discount must be between 0 and 100.");
  }

  // A subtotal of exactly 100 qualifies because the rule says "at least 100".
  const qualifiesForDiscount = subtotal >= 100;

  const discount = qualifiesForDiscount
    ? (subtotal * discountPercent) / 100
    : 0;

  const finalTotal = subtotal - discount;

  return Math.round((finalTotal + Number.EPSILON) * 100) / 100;
}

module.exports = { calculateDiscountedTotal };
```

### 9.2 The bug and the correction

The original implementation used:

```javascript
const qualifiesForDiscount = subtotal > 100;
```

This excluded an order with a subtotal of exactly 100, even though the requirement said the discount applies when the subtotal is **at least 100**.

I changed the condition to:

```javascript
const qualifiesForDiscount = subtotal >= 100;
```

The two tests that exposed the bug were:

```javascript
assert.equal(calculateDiscountedTotal(100, 10), 90);
assert.equal(calculateDiscountedTotal(100, 100), 0);
```

With the original condition, both tests failed because the function returned 100 instead of applying the discount. After the correction, both passed.

### 9.3 Verified test results

The test suite contains 74 tests. I verified it with Node.js v22.16.0.

**Before the fix:**

```text
tests 74
pass 72
fail 2
```

**After the fix:**

```text
tests 74
pass 74
fail 0
```

The command used to run the tests is:

```bash
node --test ai-unit-test-experiment.test.js
```

### 9.4 Complete Claude-generated unit test suite

The following is the complete test suite generated by Claude. The import path has been corrected to match the function filename shown above. The test expectations are based on the documented business rules, not on the original implementation.

Save this code as `ai-unit-test-experiment.test.js` if you want to reproduce the experiment:

```javascript
"use strict";

/**
 * Unit tests for calculateDiscountedTotal.
 *
 * Expected values are derived from the DOCUMENTED business rules, not from
 * the implementation:
 *   1. Discounts only apply when subtotal >= 100  ("at least 100").
 *   2. Discount percentage must be within 0..100 (inclusive).
 *   3. Final amount is rounded to 2 decimal places.
 *   4. Negative or invalid inputs are rejected.
 *
 * Run with:  node --test ai-unit-test-experiment.test.js
 */

const { describe, it } = require("node:test");
const assert = require("node:assert/strict");

// Adjust this path to wherever the function under test lives.
const { calculateDiscountedTotal } = require("./ai-unit-test-experiment.js");

const calc = calculateDiscountedTotal;

/** True if a number has no more than 2 decimal places. */
const hasAtMostTwoDecimals = (n) => Math.round(n * 100) / 100 === n;

describe("calculateDiscountedTotal", () => {
  // ---------------------------------------------------------------------------
  describe("normal inputs", () => {
    it("applies a typical percentage discount (200 - 10% = 180)", () => {
      assert.equal(calc(200, 10), 180);
    });

    it("applies a 50% discount (150 - 50% = 75)", () => {
      assert.equal(calc(150, 50), 75);
    });

    it("applies a 25% discount to a larger order (1000 - 25% = 750)", () => {
      assert.equal(calc(1000, 25), 750);
    });

    it("supports fractional discount percentages (200 - 12.5% = 175)", () => {
      assert.equal(calc(200, 12.5), 175);
    });

    it("supports very small fractional discounts (200 - 0.5% = 199)", () => {
      assert.equal(calc(200, 0.5), 199);
    });

    it("handles large subtotals (1,000,000 - 10% = 900,000)", () => {
      assert.equal(calc(1_000_000, 10), 900_000);
    });

    it("always returns a number", () => {
      assert.equal(typeof calc(250, 20), "number");
    });

    it("is deterministic: same inputs give the same output", () => {
      assert.equal(calc(321.45, 17), calc(321.45, 17));
    });
  });

  // ---------------------------------------------------------------------------
  describe("rule 1: discount threshold (subtotal must be at least 100)", () => {
    it("applies the discount at EXACTLY 100 ('at least 100' is inclusive)", () => {
      // 100 - 10% = 90. This is the key boundary test for rule 1.
      assert.equal(calc(100, 10), 90);
    });

    it("does NOT apply a discount just below the threshold (99.99)", () => {
      assert.equal(calc(99.99, 50), 99.99);
    });

    it("does NOT apply a discount well below the threshold (50)", () => {
      assert.equal(calc(50, 20), 50);
    });

    it("applies the discount just above the threshold (100.01 - 10% = 90.01)", () => {
      // 100.01 * 0.9 = 90.009 -> 90.01
      assert.equal(calc(100.01, 10), 90.01);
    });

    it("does not discount a tiny subtotal even with a 100% discount code", () => {
      assert.equal(calc(1, 100), 1);
    });

    it("returns 0 for a subtotal of 0 (nothing to discount)", () => {
      assert.equal(calc(0, 50), 0);
    });

    it("returns 0 for a subtotal of 0 with no discount", () => {
      assert.equal(calc(0, 0), 0);
    });
  });

  // ---------------------------------------------------------------------------
  describe("rule 2: discount percentage range (0 to 100 inclusive)", () => {
    describe("0% discount", () => {
      it("leaves an eligible order unchanged (200, 0% -> 200)", () => {
        assert.equal(calc(200, 0), 200);
      });

      it("leaves an order of exactly 100 unchanged (100, 0% -> 100)", () => {
        assert.equal(calc(100, 0), 100);
      });

      it("leaves an ineligible order unchanged (40, 0% -> 40)", () => {
        assert.equal(calc(40, 0), 40);
      });
    });

    describe("100% discount", () => {
      it("makes an eligible order free (200, 100% -> 0)", () => {
        assert.equal(calc(200, 100), 0);
      });

      it("makes an order of exactly 100 free (100, 100% -> 0)", () => {
        // Combines both boundaries: threshold == 100 and discount == 100.
        assert.equal(calc(100, 100), 0);
      });

      it("does not make an ineligible order free (99, 100% -> 99)", () => {
        assert.equal(calc(99, 100), 99);
      });
    });

    describe("rejects out-of-range values", () => {
      for (const bad of [-1, -0.01, 100.01, 101, 1000, -100]) {
        it(`throws for discount = ${bad}`, () => {
          assert.throws(() => calc(200, bad), Error);
        });
      }

      it("validates the discount even when the order is below the threshold", () => {
        // The range rule must hold regardless of whether a discount would apply.
        assert.throws(() => calc(50, 150), Error);
        assert.throws(() => calc(50, -5), Error);
      });
    });
  });

  // ---------------------------------------------------------------------------
  describe("rule 3: rounding to 2 decimal places", () => {
    it("rounds down when the third decimal is below 5 (123.45 - 15% = 104.93)", () => {
      // 123.45 * 0.85 = 104.9325
      assert.equal(calc(123.45, 15), 104.93);
    });

    it("rounds down when the third decimal is small (199.99 - 10% = 179.99)", () => {
      // 199.99 * 0.9 = 179.991 -> 179.99
      assert.equal(calc(199.99, 10), 179.99);
    });

    it("rounds correctly with a long fractional discount (100.5 - 33.33% = 67.00)", () => {
      // discount = 33.49665; total = 67.00335 -> 67
      assert.equal(calc(100.5, 33.33), 67);
    });

    it("rounds up when the third decimal is above 5 (101 - 33.33% = 67.34)", () => {
      // discount = 33.6633; total = 67.3367 -> 67.34
      assert.equal(calc(101, 33.33), 67.34);
    });

    it("keeps an exact 2-decimal result unchanged (200 - 33.33% = 133.34)", () => {
      // discount = 66.66; total = 133.34
      assert.equal(calc(200, 33.33), 133.34);
    });

    it("rounds thirds correctly (300 - 33.3333...% style input = 200.00)", () => {
      // 300 * (100/3)/100 = 100 -> 200
      assert.equal(calc(300, 100 / 3), 200);
    });

    it("rounds an ineligible subtotal that has more than 2 decimals (19.999 -> 20)", () => {
      // Rule 3 applies to the final amount even when no discount is given.
      assert.equal(calc(19.999, 50), 20);
    });

    it("rounds half up on a tie (1.005 -> 1.01), not down due to float error", () => {
      assert.equal(calc(1.005, 0), 1.01);
    });

    it("avoids classic float artefacts (0.1 + 0.2 -> 0.3)", () => {
      assert.equal(calc(0.1 + 0.2, 0), 0.3);
    });

    it("does not leave float noise in a discounted result (110 - 10% = 99)", () => {
      assert.equal(calc(110, 10), 99);
    });

    it("never returns more than 2 decimal places across many inputs", () => {
      for (const subtotal of [100, 100.01, 123.456, 999.999, 5000.1234]) {
        for (const pct of [0, 0.1, 7.5, 33.33, 66.67, 99.99, 100]) {
          const result = calc(subtotal, pct);
          assert.ok(
            hasAtMostTwoDecimals(result),
            `calc(${subtotal}, ${pct}) = ${result} has more than 2 decimals`
          );
        }
      }
    });
  });

  // ---------------------------------------------------------------------------
  describe("result sanity (properties derived from the rules)", () => {
    it("never returns a negative result for valid inputs", () => {
      for (const subtotal of [0, 1, 99.99, 100, 250.75, 10_000]) {
        for (const pct of [0, 1, 50, 99.99, 100]) {
          assert.ok(calc(subtotal, pct) >= 0, `calc(${subtotal}, ${pct}) < 0`);
        }
      }
    });

    it("never returns more than the (rounded) subtotal", () => {
      for (const subtotal of [0, 1, 99.99, 100, 250.75, 10_000]) {
        for (const pct of [0, 1, 50, 99.99, 100]) {
          assert.ok(
            calc(subtotal, pct) <= Math.round(subtotal * 100) / 100,
            `calc(${subtotal}, ${pct}) exceeds subtotal`
          );
        }
      }
    });

    it("a larger discount never yields a larger total (monotonic, eligible order)", () => {
      let previous = Infinity;
      for (let pct = 0; pct <= 100; pct += 5) {
        const result = calc(250, pct);
        assert.ok(result <= previous, `total increased at ${pct}%`);
        previous = result;
      }
    });
  });

  // ---------------------------------------------------------------------------
  describe("rule 4: invalid subtotal is rejected", () => {
    const badSubtotals = [
      ["negative integer", -1],
      ["negative decimal", -0.01],
      ["large negative", -1000],
      ["NaN", NaN],
      ["Infinity", Infinity],
      ["-Infinity", -Infinity],
      ["numeric string", "100"],
      ["empty string", ""],
      ["null", null],
      ["undefined", undefined],
      ["boolean", true],
      ["object", {}],
      ["array", [100]],
      ["BigInt", 100n],
    ];

    for (const [label, value] of badSubtotals) {
      it(`throws for subtotal: ${label}`, () => {
        assert.throws(() => calc(value, 10), Error);
      });
    }

    it("throws when called with no arguments", () => {
      assert.throws(() => calc(), Error);
    });
  });

  // ---------------------------------------------------------------------------
  describe("rule 4: invalid discountPercent is rejected", () => {
    const badDiscounts = [
      ["NaN", NaN],
      ["Infinity", Infinity],
      ["-Infinity", -Infinity],
      ["numeric string", "10"],
      ["empty string", ""],
      ["null", null],
      ["undefined", undefined],
      ["boolean", false],
      ["object", {}],
      ["array", [10]],
      ["BigInt", 10n],
    ];

    for (const [label, value] of badDiscounts) {
      it(`throws for discount: ${label}`, () => {
        assert.throws(() => calc(200, value), Error);
      });
    }

    it("throws when the discount argument is omitted", () => {
      assert.throws(() => calc(200), Error);
    });

    it("rejects invalid discounts even for an ineligible (<100) subtotal", () => {
      assert.throws(() => calc(50, NaN), Error);
    });

    it("rejects when both arguments are invalid", () => {
      assert.throws(() => calc(NaN, NaN), Error);
    });
  });

  // ---------------------------------------------------------------------------
  describe("error types (implementation contract, beyond the documented rules)", () => {
    it("throws TypeError for a non-number or negative subtotal", () => {
      assert.throws(() => calc("100", 10), TypeError);
      assert.throws(() => calc(-5, 10), TypeError);
      assert.throws(() => calc(NaN, 10), TypeError);
    });

    it("throws RangeError for a numeric but out-of-range discount", () => {
      assert.throws(() => calc(200, -1), RangeError);
      assert.throws(() => calc(200, 101), RangeError);
      assert.throws(() => calc(200, Infinity), RangeError);
    });

    it("throws a descriptive message for each failure", () => {
      assert.throws(() => calc(-1, 10), /subtotal/i);
      assert.throws(() => calc(200, 101), /discount/i);
    });
  });
});
```

### 9.5 Reproducing the experiment using the contents of this document

To reproduce the experiment locally:

1. Create a folder named `ai-unit-test-experiment`.
2. Copy the corrected JavaScript function from section 9.1 into `ai-unit-test-experiment.js`.
3. Copy the test suite from section 9.4 into `ai-unit-test-experiment.test.js`.
4. Run `node --test ai-unit-test-experiment.test.js` from that folder.
5. The final corrected implementation should produce 74 passing tests and 0 failing tests.

To reproduce the original failure, temporarily change `subtotal >= 100` back to `subtotal > 100`. The two tests for a subtotal of exactly 100 should then fail. Restore `>=` after observing the result.

This keeps the implementation, test code, reasoning and verification evidence together in this single Markdown document.

## 10. References

- [OWASP GenAI Security Project — Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [GitHub Copilot — Responsible use](https://docs.github.com/en/copilot/responsible-use)
- [NIST — Artificial Intelligence Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

*These general resources provide additional guidance. Focus Bear's internal policies and instructions take priority for company work.*
