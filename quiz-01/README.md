# Quiz 01 – Roman Numeral Testing

This quiz implements and tests a Roman numeral converter using Python and pytest. The program converts Roman numeral strings into their corresponding integer values.

## Overview

The `convert()` function converts Roman numerals into integers by applying the basic Roman numeral values and subtractive notation. The implementation also handles mixed-case input and raises a `ValueError` for invalid Roman numeral combinations.

## Files

| File | Description |
|---|---|
| `solution.py` | Contains the `convert()` function that converts Roman numeral strings into integers. |
| `test_solution.py` | Contains automated pytest test cases to verify the correctness of the Roman numeral converter. |

## Test Coverage
- Single Roman numeral symbols
- Multiple symbols
- Subtractive notation
- Mixed cases
- Invalid cases

## How to Run

`pytest test_solution.py -v`


## Sample Output

```text
test_solution.py::test_single_symbol PASSED                                                                                                    [ 20%]
test_solution.py::test_multiple_symbols PASSED                                                                                                 [ 40%]
test_solution.py::test_subtractive_notation PASSED                                                                                             [ 60%]
test_solution.py::test_mixed_case PASSED                                                                                                       [ 80%]
test_solution.py::test_invalid_roman PASSED                                                                                                    [100%]

============================== 5 passed in 0.00s ==============================
```