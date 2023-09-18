## Function Signature
```python
def print_Color(Input: str, colors: list, print_END: str = '\n', advanced_mode: bool = False):
```

## Parameters
- `Input` (str): The input string to be printed. In advanced mode, '~*' is used to separate different parts of the string to be printed in different colors.
- `colors` (list): A list of colors for the text. In non-advanced mode, only the first color in the list is used. In advanced mode, each color corresponds to a part of the input string separated by '~*'.
- `print_END` (str): The string appended after the final output, default is '\\n'.
- `advanced_mode` (bool): If True, enables advanced mode that allows multiple colors in one string. Default is False.
