- `E   TypeError: unsupported operand type(s) for |: 'type' and 'type'`
  - **description**: incompatibility between the new use of pipe (`|`) instead of `or` and pydantic types validation
  - **how to solve**: `pydantic==1.10.9` and `python 3.10` (or higher?)
- `<NameOfAClass>TestCase has no attribute <name_of_fixture>` *(in conftest.py)*
  - **description**:  unittest.TestCase methods cannot directly receive fixture function arguments
  - **how to solve**: *"inject"* fixtures with a class method as follows:
```python
@pytest.fixture(autouse=True)
def __inject_fixtures(self, mocker):
    self.mocker = mocker
```