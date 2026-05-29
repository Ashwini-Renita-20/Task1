# Calculator Application Test Cases

## Application Under Test

Calculator Website: https://dunizb.github.io/sCalc/

---

# Objective

To perform manual testing on the calculator application and verify arithmetic operations, validation handling, and calculator functionalities.

---

# Test Cases

| TC ID  | Test Scenario                          | Preconditions                 | Test Steps                       | Test Data  | Expected Result                             | Priority | Status |
| ------ | -------------------------------------- | ----------------------------- | -------------------------------- | ---------- | ------------------------------------------- | -------- | ------ |
| TC_001 | Verify Calculator UI Load              | Calculator website accessible | Open calculator website          | N/A        | Calculator should load properly             | High     | Pass   |
| TC_002 | Verify Addition                        | Calculator opened             | Enter 5 + 3 and click =          | 5 + 3      | Result should display 8                     | High     | Pass   |
| TC_003 | Verify Subtraction                     | Calculator opened             | Enter 20 - 8 and click =         | 20 - 8     | Result should display 12                    | High     | Pass   |
| TC_004 | Verify Multiplication                  | Calculator opened             | Enter 7 × 6 and click =          | 7 × 6      | Result should display 42                    | High     | Pass   |
| TC_005 | Verify Division                        | Calculator opened             | Enter 20 ÷ 4 and click =         | 20 ÷ 4     | Result should display 5                     | High     | Pass   |
| TC_006 | Verify Decimal Calculation             | Calculator opened             | Enter 5.5 + 2.3 and click =      | 5.5 + 2.3  | Result should display 7.8                   | Medium   | Pass   |
| TC_007 | Verify Negative Number Calculation     | Calculator opened             | Enter -5 + 3 and click =         | -5 + 3     | Result should display -2                    | Medium   | Pass   |
| TC_008 | Verify Division by Zero                | Calculator opened             | Enter 10 ÷ 0 and click =         | 10 ÷ 0     | Error message should appear                 | High     | Pass   |
| TC_009 | Verify Percentage Calculation          | Calculator opened             | Enter 50 %                       | 50 %       | Result should display 0.5                   | Medium   | Fail   |
| TC_010 | Verify Large Number Calculation        | Calculator opened             | Enter 999999 + 1 and click =     | 999999 + 1 | Result should display 1000000               | Low      | Pass   |
| TC_011 | Verify Clear Button                    | Calculator opened             | Perform calculation and click CE | Any values | Calculator should reset                     | Medium   | Pass   |
| TC_012 | Verify Backspace Button                | Calculator opened             | Enter 123 and click ←            | 123        | Result should display 12                    | Medium   | Pass   |
| TC_013 | Verify Multiple Operations             | Calculator opened             | Enter 2 + 3 × 4 and click =      | 2 + 3 × 4  | Result should display 14                    | High     | Fail   |
| TC_014 | Verify Continuous Operators Validation | Calculator opened             | Press + multiple times           | +++        | Calculator should prevent invalid operators | Medium   | Pass   |

---

# Edge Case Testing

| Edge Case ID | Scenario                    | Expected Result                     | Actual Result                              | Status |
| ------------ | --------------------------- | ----------------------------------- | ------------------------------------------ | ------ |
| EC_001       | Divide by zero              | Error should appear                 | Calculator handled operation without crash | Pass   |
| EC_002       | Multiple operators together | Invalid operators should be blocked | ++ not allowed                             | Pass   |
| EC_003       | Percentage calculation      | Result should display 0.5           | Displayed 0                                | Fail   |
| EC_004       | BODMAS calculation          | Result should display 14            | Displayed 20                               | Fail   |

---

# Bugs Identified

| Bug ID  | Description                                    | Severity | Status |
| ------- | ---------------------------------------------- | -------- | ------ |
| BUG_001 | Percentage calculation returns incorrect value | Medium   | Open   |
| BUG_002 | Calculator does not follow BODMAS rule         | High     | Open   |

---

# Test Summary

| Total Test Cases | Passed | Failed |
| ---------------- | ------ | ------ |
| 14               | 12     | 2      |

---

# Conclusion

The calculator application was manually tested for arithmetic operations, validations, UI behavior, and edge cases.

Most functionalities worked correctly, including:

* Addition
* Subtraction
* Multiplication
* Division
* Clear button
* Backspace validation
* Operator validation

However, defects were identified in:

* Percentage calculation
* BODMAS/operator precedence handling

These issues should be fixed to improve calculation accuracy and overall application reliability.
