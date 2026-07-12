# Setup

**Set python version to 3.10.11**

```bash
pyenv local 3.10.11
```


# Issues

### Pytest AssertionErrors

```bash
FAILED tests/e2e/test_e2e.py::test_calculator_add - AssertionError: assert '' == 'Result: 15'
FAILED tests/e2e/test_e2e.py::test_calculator_divide_by_zero - AssertionError: assert '' == 'Error: Canno...vide by zero!'
```

   Replaced:
```bash
assert page.inner_text('#result') == 'Result: 15'
```
   With:
```bash
expect(page.locator("#result")).to_have_text("Result: 15")
```

   Replaced:
```bash
assert page.inner_text('#result') == 'Error: Cannot divide by zero!'
```
   With:
```bash
expect(page.locator("#result")).to_have_text("Error: Cannot divide by zero!")
```