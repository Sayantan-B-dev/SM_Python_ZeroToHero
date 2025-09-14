# 047-__name__ and __main__

## 1. Python Version Evolution and Compatibility

### Major Python Versions Overview

**Python Version Timeline:**

**Python 2.x Series (Legacy - End of Life January 2020):**
- Python 2.0 (2000) - List comprehensions, garbage collection
- Python 2.2 (2001) - New-style classes, generators
- Python 2.7 (2010) - Final Python 2.x release, extended support until 2020

**Python 3.x Series (Current):**
- Python 3.0 (2008) - Major breaking changes, Unicode by default
- Python 3.6 (2016) - F-strings, variable annotations
- Python 3.7 (2018) - Dataclasses, context variables
- Python 3.8 (2019) - Walrus operator, positional-only parameters
- Python 3.9 (2020) - Dictionary merge operators, type hinting improvements
- Python 3.10 (2021) - Structural pattern matching, better error messages
- Python 3.11 (2022) - Performance improvements, exception groups
- Python 3.12 (2023) - Improved error messages, performance optimizations

### Version-Specific Feature Examples

**Python 2 vs Python 3 Key Differences:**
```python
# Python 2 (Legacy)
print "Hello World"  # Print statement
unicode_string = u"Hello"  # Explicit unicode
division = 5/2  # Integer division result: 2
range_object = xrange(1000)  # xrange function

# Python 3 (Current)
print("Hello World")  # Print function
unicode_string = "Hello"  # Unicode by default
division = 5/2  # True division result: 2.5
range_object = range(1000)  # range function
```

**Version-Specific Feature Evolution:**
```python
# Python 3.6+ f-strings
name = "Alice"
age = 30
# New way (3.6+)
message = f"Hello {name}, you are {age} years old"

# Old ways (still valid)
message = "Hello {}, you are {} years old".format(name, age)
message = "Hello %s, you are %d years old" % (name, age)

# Python 3.8+ Walrus operator
# New way (3.8+)
if (length := len(data)) > 10:
    print(f"Data is long: {length} items")

# Old way
length = len(data)
if length > 10:
    print(f"Data is long: {length} items")

# Python 3.10+ Pattern matching
def process_data(data):
    match data:
        case {'type': 'user', 'name': str(name)}:
            return f"Processing user: {name}"
        case {'type': 'product', 'id': int(product_id)}:
            return f"Processing product: {product_id}"
        case _:
            return "Unknown data type"
```

### Version Detection and Compatibility

**Runtime Version Detection:**
```python
import sys

def check_python_version():
    """Display comprehensive Python version information."""
    print(f"Python version: {sys.version}")
    print(f"Version info: {sys.version_info}")
    print(f"Major version: {sys.version_info.major}")
    print(f"Minor version: {sys.version_info.minor}")
    print(f"Micro version: {sys.version_info.micro}")
    
    # Version-specific feature checking
    if sys.version_info >= (3, 8):
        print("Walrus operator available")
    if sys.version_info >= (3, 6):
        print("F-strings available")

# Conditional imports based on version
try:
    from functools import cached_property  # Python 3.8+
except ImportError:
    from functools import lru_cache
    def cached_property(func):
        return property(lru_cache()(func))
```

**Version Compatibility Strategies:**
```python
# Future imports for backward compatibility
from __future__ import print_function  # Python 2/3 compatibility
from __future__ import division        # True division in Python 2
from __future__ import unicode_literals  # Unicode strings in Python 2

# Six library approach (Python 2/3 compatibility)
import six

if six.PY2:
    string_types = basestring
elif six.PY3:
    string_types = str

def is_string(obj):
    return isinstance(obj, string_types)

# Modern approach with version checking
import sys

if sys.version_info[0] == 3:
    string_types = str
    integer_types = int
    text_type = str
else:  # Python 2
    string_types = basestring
    integer_types = (int, long)
    text_type = unicode
```

## 2. __name__ Variable: Complete Understanding

### What is __name__?

**Definition and Purpose:**
The `__name__` variable is a built-in Python variable that contains the name of the current module. Python automatically sets this variable for every module when it's imported or executed.

**Basic __name__ Behavior:**
```python
# file: my_module.py
print(f"Module name: {__name__}")

def greet(name):
    print(f"Hello, {name}!")
    print(f"Called from module: {__name__}")

class Calculator:
    def __init__(self):
        print(f"Calculator created in module: {__name__}")
    
    def add(self, a, b):
        return a + b

# When this file is run directly: __name__ == "__main__"
# When this file is imported: __name__ == "my_module"
```

**__name__ in Different Execution Contexts:**
```python
# file: main_script.py
import my_module  # __name__ in my_module will be "my_module"
import sys

print(f"Main script __name__: {__name__}")  # "__main__"
print(f"Imported module __name__: {my_module.__name__}")  # "my_module"

# Module information
print(f"All loaded modules: {list(sys.modules.keys())}")
```

### Detailed __name__ Mechanics

**Module Import vs Direct Execution:**
```python
# file: demo_module.py
print("This always executes")
print(f"__name__ value: {__name__}")

def main_function():
    print("Main function called")

def helper_function():
    print("Helper function called")

# This conditional block demonstrates __name__ usage
if __name__ == "__main__":
    print("Running as main script")
    main_function()
else:
    print("Module was imported")

# Scenario 1: python demo_module.py
# Output: 
# This always executes
# __name__ value: __main__
# Running as main script
# Main function called

# Scenario 2: import demo_module
# Output:
# This always executes
# __name__ value: demo_module
# Module was imported
```

**Advanced __name__ Usage Patterns:**
```python
# file: advanced_module.py
import logging

# Module-level configuration
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)  # Uses module name for logger

class DataProcessor:
    def __init__(self):
        self.logger = logging.getLogger(f"{__name__}.{self.__class__.__name__}")
        self.logger.info("DataProcessor initialized")
    
    def process(self, data):
        self.logger.info(f"Processing {len(data)} items")
        return [item.upper() for item in data]

def standalone_function():
    """Function that behaves differently when module is main."""
    if __name__ == "__main__":
        # Interactive mode behavior
        data = input("Enter data to process: ").split()
    else:
        # Import mode behavior
        data = ["sample", "data"]
    
    processor = DataProcessor()
    return processor.process(data)

# Module testing when run directly
if __name__ == "__main__":
    print("Testing module functionality")
    result = standalone_function()
    print(f"Result: {result}")
```

## 3. if __name__ == "__main__": Pattern Deep Dive

### Standard Usage Pattern

**Basic Implementation:**
```python
# file: calculator.py
"""A simple calculator module with command-line interface."""

def add(a, b):
    """Add two numbers."""
    return a + b

def subtract(a, b):
    """Subtract second number from first."""
    return a - b

def multiply(a, b):
    """Multiply two numbers."""
    return a * b

def divide(a, b):
    """Divide first number by second."""
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b

def main():
    """Main function for command-line usage."""
    print("Calculator Module")
    print("Available operations: add, subtract, multiply, divide")
    
    try:
        a = float(input("Enter first number: "))
        b = float(input("Enter second number: "))
        operation = input("Enter operation: ").lower()
        
        operations = {
            'add': add,
            'subtract': subtract,
            'multiply': multiply,
            'divide': divide
        }
        
        if operation in operations:
            result = operations[operation](a, b)
            print(f"Result: {result}")
        else:
            print("Invalid operation")
    except ValueError as e:
        print(f"Error: {e}")
    except Exception as e:
        print(f"Unexpected error: {e}")

# This allows the module to be both imported and run standalone
if __name__ == "__main__":
    main()
```

### Advanced __main__ Patterns

**Comprehensive Main Block Structure:**
```python
# file: data_analyzer.py
import argparse
import sys
import logging
from pathlib import Path

class DataAnalyzer:
    def __init__(self, config=None):
        self.config = config or {}
        self.setup_logging()
    
    def setup_logging(self):
        level = self.config.get('log_level', 'INFO')
        logging.basicConfig(level=getattr(logging, level))
        self.logger = logging.getLogger(__name__)
    
    def analyze_file(self, filepath):
        """Analyze data from file."""
        self.logger.info(f"Analyzing file: {filepath}")
        # Analysis logic here
        return {"status": "success", "records": 100}
    
    def generate_report(self, analysis_result):
        """Generate analysis report."""
        self.logger.info("Generating report")
        return f"Analysis complete. Found {analysis_result['records']} records."

def create_argument_parser():
    """Create command-line argument parser."""
    parser = argparse.ArgumentParser(
        description="Data Analysis Tool",
        epilog="Example: python data_analyzer.py --file data.csv --verbose"
    )
    parser.add_argument(
        '--file', '-f',
        type=Path,
        required=True,
        help='Path to data file'
    )
    parser.add_argument(
        '--output', '-o',
        type=Path,
        help='Output file path (default: stdout)'
    )
    parser.add_argument(
        '--verbose', '-v',
        action='store_true',
        help='Enable verbose logging'
    )
    return parser

def main():
    """Main entry point for command-line usage."""
    parser = create_argument_parser()
    args = parser.parse_args()
    
    # Configuration based on arguments
    config = {
        'log_level': 'DEBUG' if args.verbose else 'INFO'
    }
    
    # Initialize analyzer
    analyzer = DataAnalyzer(config)
    
    try:
        # Validate input file
        if not args.file.exists():
            print(f"Error: File {args.file} does not exist", file=sys.stderr)
            sys.exit(1)
        
        # Perform analysis
        result = analyzer.analyze_file(args.file)
        report = analyzer.generate_report(result)
        
        # Output results
        if args.output:
            args.output.write_text(report)
            print(f"Report saved to {args.output}")
        else:
            print(report)
    
    except Exception as e:
        print(f"Error during analysis: {e}", file=sys.stderr)
        sys.exit(1)

# Enable both import and direct execution
if __name__ == "__main__":
    main()
```

### Testing with __main__ Pattern

**Unit Testing Integration:**
```python
# file: math_utils.py
"""Mathematical utility functions with built-in testing."""

import unittest
import doctest

def factorial(n):
    """
    Calculate factorial of a number.
    
    Args:
        n (int): Non-negative integer
    
    Returns:
        int: Factorial of n
    
    Examples:
        >>> factorial(5)
        120
        >>> factorial(0)
        1
        >>> factorial(3)
        6
    """
    if n < 0:
        raise ValueError("Factorial is not defined for negative numbers")
    if n == 0 or n == 1:
        return 1
    return n * factorial(n - 1)

def is_prime(n):
    """
    Check if a number is prime.
    
    Examples:
        >>> is_prime(7)
        True
        >>> is_prime(4)
        False
        >>> is_prime(2)
        True
    """
    if n < 2:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True

class TestMathUtils(unittest.TestCase):
    """Unit tests for math utilities."""
    
    def test_factorial(self):
        self.assertEqual(factorial(5), 120)
        self.assertEqual(factorial(0), 1)
        self.assertEqual(factorial(1), 1)
    
    def test_factorial_negative(self):
        with self.assertRaises(ValueError):
            factorial(-1)
    
    def test_is_prime(self):
        self.assertTrue(is_prime(7))
        self.assertFalse(is_prime(4))
        self.assertTrue(is_prime(2))
        self.assertFalse(is_prime(1))

def run_tests():
    """Run all tests for this module."""
    print("Running doctests...")
    doctest.testmod(verbose=True)
    
    print("\nRunning unit tests...")
    unittest.main(argv=[''], verbosity=2, exit=False)

def interactive_mode():
    """Interactive mode for testing functions."""
    print("Math Utils Interactive Mode")
    print("Available functions: factorial, is_prime")
    
    while True:
        try:
            command = input("\nEnter command (or 'quit'): ").strip()
            if command.lower() in ['quit', 'exit', 'q']:
                break
            
            if command.startswith('factorial('):
                result = eval(command)
                print(f"Result: {result}")
            elif command.startswith('is_prime('):
                result = eval(command)
                print(f"Result: {result}")
            else:
                print("Invalid command. Use factorial(n) or is_prime(n)")
        
        except Exception as e:
            print(f"Error: {e}")

def main():
    """Main function with multiple execution modes."""
    import sys
    
    if len(sys.argv) > 1:
        if sys.argv[1] == 'test':
            run_tests()
        elif sys.argv[1] == 'interactive':
            interactive_mode()
        else:
            print("Usage: python math_utils.py [test|interactive]")
    else:
        # Default behavior
        print("Math Utils Module")
        print("Run with 'test' for testing or 'interactive' for interactive mode")

if __name__ == "__main__":
    main()
```

## 4. Interview-Relevant Questions and Answers

### Common Interview Questions

**Question 1: "Explain the difference between running a Python file directly and importing it as a module."**

**Structured Answer:**
```python
# file: example.py
print("This code always executes")
print(f"Current __name__ value: {__name__}")

def my_function():
    return "Function called"

# This block only executes when file is run directly
if __name__ == "__main__":
    print("File executed directly")
    print(my_function())

# Direct execution: python example.py
# Output:
# This code always executes
# Current __name__ value: __main__
# File executed directly
# Function called

# Import execution: import example
# Output:
# This code always executes
# Current __name__ value: example
```

**Key Points to Mention:**
- When a Python file is executed directly, Python sets `__name__` to `"__main__"`
- When a file is imported, `__name__` is set to the module name
- Code outside functions/classes always executes during import
- The `if __name__ == "__main__":` pattern prevents code from running during import

**Question 2: "What are the benefits of using if __name__ == '__main__'?"**

**Benefits Explanation:**
```python
# Benefits demonstration
# file: utilities.py

# 1. REUSABILITY - Module can be both imported and executed
def process_data(data):
    """Utility function that can be imported."""
    return [item.upper() for item in data]

# 2. TESTING - Built-in testing capability
def test_process_data():
    """Test function for process_data."""
    test_data = ['hello', 'world']
    expected = ['HELLO', 'WORLD']
    result = process_data(test_data)
    assert result == expected, f"Expected {expected}, got {result}"
    print("✓ process_data test passed")

# 3. COMMAND-LINE INTERFACE - Script functionality
def main():
    """Command-line interface."""
    import sys
    if len(sys.argv) > 1:
        data = sys.argv[1:]
        result = process_data(data)
        print("Processed data:", result)
    else:
        print("Usage: python utilities.py word1 word2 ...")

# 4. DEMONSTRATION - Show module capabilities
if __name__ == "__main__":
    print("Running utilities.py directly")
    test_process_data()
    main()

# When imported: only functions are available
# When executed: tests run and CLI is available
```

**Question 3: "How do you handle different Python versions in your code?"**

**Version Handling Strategies:**
```python
import sys

# Strategy 1: Version checking
def version_dependent_function():
    """Function that adapts to Python version."""
    if sys.version_info >= (3, 8):
        # Use walrus operator (Python 3.8+)
        def process_items(items):
            return [item for item in items if (length := len(item)) > 3]
    else:
        # Fallback for older versions
        def process_items(items):
            result = []
            for item in items:
                length = len(item)
                if length > 3:
                    result.append(item)
            return result
    
    return process_items

# Strategy 2: Feature detection
def safe_import_example():
    """Safely import version-specific modules."""
    try:
        from functools import cached_property  # Python 3.8+
        return cached_property
    except ImportError:
        # Fallback implementation
        from functools import lru_cache
        
        def cached_property(func):
            """Simple cached property implementation."""
            return property(lru_cache(maxsize=1)(func))
        
        return cached_property

# Strategy 3: Conditional imports
if sys.version_info[0] == 2:  # Python 2
    string_types = (basestring,)
    integer_types = (int, long)
elif sys.version_info[0] == 3:  # Python 3
    string_types = (str,)
    integer_types = (int,)

def is_string(obj):
    """Cross-version string type checking."""
    return isinstance(obj, string_types)
```

### Best Practices Summary

**Module Design Best Practices:**
```python
# file: best_practices_example.py
"""
Module demonstrating best practices for __name__ and __main__.

This module shows proper structure for a Python module that can be
both imported and executed directly.
"""

import sys
import logging
from typing import List, Optional

# Module-level constants and configuration
DEFAULT_CONFIG = {
    'debug': False,
    'log_level': 'INFO'
}

# Set up module logger using __name__
logger = logging.getLogger(__name__)

class ModuleClass:
    """Example class showing proper initialization."""
    
    def __init__(self, config: Optional[dict] = None):
        self.config = config or DEFAULT_CONFIG
        logger.info(f"Initialized {self.__class__.__name__}")
    
    def process(self, data: List[str]) -> List[str]:
        """Process data according to configuration."""
        logger.debug(f"Processing {len(data)} items")
        return [item.upper() for item in data]

def module_function(data: List[str]) -> List[str]:
    """Standalone function that can be imported."""
    return [item.strip() for item in data if item.strip()]

def setup_logging(level: str = 'INFO') -> None:
    """Configure logging for the module."""
    logging.basicConfig(
        level=getattr(logging, level.upper()),
        format='%(name)s - %(levelname)s - %(message)s'
    )

def run_tests() -> bool:
    """Run module self-tests."""
    try:
        # Test module_function
        test_data = ['  hello  ', '', '  world  ']
        expected = ['hello', 'world']
        result = module_function(test_data)
        assert result == expected
        
        # Test ModuleClass
        processor = ModuleClass()
        test_data2 = ['hello', 'world']
        result2 = processor.process(test_data2)
        assert result2 == ['HELLO', 'WORLD']
        
        print("✓ All tests passed")
        return True
    except AssertionError:
        print("✗ Tests failed")
        return False

def main() -> None:
    """Main entry point for direct execution."""
    print(f"Running {__name__} module")
    
    # Setup logging
    setup_logging('DEBUG')
    
    # Run tests
    if not run_tests():
        sys.exit(1)
    
    # Interactive mode
    print("Enter data to process (comma-separated):")
    user_input = input().split(',')
    
    cleaned_data = module_function(user_input)
    processor = ModuleClass({'debug': True})
    processed_data = processor.process(cleaned_data)
    
    print(f"Result: {processed_data}")

# Standard Python module pattern
if __name__ == "__main__":
    main()
```