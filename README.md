# st211-quizzes-6805140003

This repository contains laboratory exercises and quizzes completed throughout the **192-211 Automated Software Testing** course. It includes Python programming exercises, automated testing examples, and practical applications of `pytest`.

The repository is organized by lab and quiz number to make the exercises easy to navigate and review.

## Author
Name: Chu Myat Sandi Tun  
Student ID: 6805140003
Course: Automated Software Testing

## Repository Structure – Labs & Quizzes

```text
st211-quizzes-6805140003/
│
├── Lab-01/       # Testing Fundamentals
├── Lab-02/       # Test Organization and Assertions
├── Lab-03/       # Pytest Features
├── Lab-04/       # Fixtures and Test Setup
├── Lab-05/       # Parameterized and Data-Driven Testing
├── Lab-06/       # Mocking and Test Doubles
├── Lab-07/       # Code Coverage and Quality Metrics
│
├── quiz-01/      # Roman Numeral Testing
│
├── .gitignore
└── README.md
```

Each lab and quiz folder contains its corresponding Python source files, test files, and a README.md explaining the exercises, concepts, and instructions for running the tests.

## Technologies Used

- **Python** – Programming language used for the exercises.
- **pytest** – Framework for writing and running automated tests.
- **pytest-cov** – Plugin for measuring test coverage.
- **Git & GitHub** – Version control and repository management.

## Development Environment

The exercises in this repository were developed and tested using the following environment:

- **Operating System:** macOS
- **Programming Language:** Python 3.13.3
- **Testing Framework:** pytest
- **Coverage Tool:** pytest-cov (Lab-07)
- **Code Editor:** Visual Studio Code

## Running the Tests

Navigate to the lab or quiz folder you want to run.

For example, to run Lab-01:

```bash
cd Lab-01
python -m pytest -v
```

To run a specific test file:

```bash
python -m pytest test_calculator.py -v
```

To run Quiz-01:

```bash
cd quiz-01
python -m pytest -v
```

**Note:** Some exercises demonstrate specific pytest behaviors, configurations, or intentionally failing test cases. Refer to the README.md inside each folder for the appropriate execution instructions.

## Learning Topics

The repository covers the following topics:

- Testing fundamentals and basic assertions
- Test organization and test independence
- Pytest markers, skips, strictness, and other features
- Fixtures, setup, teardown, and fixture scopes
- Parameterized and data-driven testing
- Mocking, patching, and test doubles
- Code coverage and branch coverage
- Writing and executing automated test cases