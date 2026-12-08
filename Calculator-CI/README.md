# Calculator CI Lab

## Objective
Build a simple Python calculator, verify its arithmetic operations with automated unit tests, and configure GitHub Actions to run those tests automatically.

## Project structure

```text
Calculator-CI/
├── calculator.py
├── tests/
│   └── test_calculator.py
├── .github/
│   └── workflows/
│       └── ci.yml
└── README.md
```

## Calculator functionality
The `calculate(a, b, operation)` function supports:
- Addition (`+`)
- Subtraction (`-`)
- Multiplication (`*`)
- Division (`/`)

It rejects non-numeric operands and unsupported operators. Division by zero raises Python's `ZeroDivisionError`.

Run the interactive calculator with:

```bash
python calculator.py
```

Type `exit` when asked for an operation to quit.

## Automated tests
The tests use Python's built-in `unittest` framework. They cover positive and negative numbers, zero, decimal values, all four operations, division by zero, unsupported operations, and invalid operand types.

Run the tests from the project root:

```bash
python -m unittest discover -s tests -v
```

## Continuous Integration
The workflow is stored at `.github/workflows/ci.yml`. GitHub Actions runs on:
- Pushes to `main` or `master`
- Pull requests targeting `main` or `master`
- Manual execution using `workflow_dispatch`

The workflow checks out the repository, sets up Python 3.12, and runs the unit tests. A failed test causes the CI job to fail.

## Local verification
The supplied project was tested locally with:

```bash
python -m unittest discover -s tests -v
```

Result: **23 tests passed**.

This confirms the tests pass locally. To verify the hosted CI run, push this project to a GitHub repository and check the **Actions** tab. A local test run does not by itself prove that GitHub Actions has run remotely.

## Steps to run CI on GitHub
1. Create a new repository on GitHub.
2. Open a terminal in this project folder.
3. Run `git init` if the folder is not already a Git repository.
4. Add and commit the project files: `git add .` then `git commit -m "Add calculator and CI tests"`.
5. Add your GitHub repository as the remote and push the `main` branch.
6. Open the repository's **Actions** tab and inspect the **Calculator CI** workflow run.

The workflow file is already in the required `.github/workflows/` directory.
