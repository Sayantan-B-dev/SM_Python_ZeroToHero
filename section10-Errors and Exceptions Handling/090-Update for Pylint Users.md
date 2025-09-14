# 090-Update for Pylint Users

### 🔧 Key Updates in Pylint 2.13.9

1. **Improved Configuration Handling**

   * The `--recursive=y` option now respects ignore configuration options, improving the handling of recursive linting scenarios. ([Pylint][1])

2. **Bug Fixes**

   * Resolved false positives for `no-name-in-module` and `import-error` related to `numpy.distutils` and `pydantic`.
   * Fixed an `IndexError` crash in the `uninferable_final_decorators` method.
   * Addressed crashes in `unnecessary-dict-index-lookup` when subscripting an attribute.
   * Corrected a crash when accessing `__code__` and assigning it to a variable.
   * Fixed a false positive for `undefined-loop-variable` when using `enumerate()`. ([Pylint][1])

---

### 📦 Installation

To install or upgrade to Pylint 2.13.9, use the following command:

```bash
pip install --upgrade pylint
```

For Conda users, you can install it via:

```bash
conda install pylint=2.13.9
```

---

### 📚 Learn More

For a comprehensive list of changes and detailed information, refer to the [Pylint 2.13.9 Changelog](https://pylint.pycqa.org/en/v2.13.9/whatsnew/changelog.html).

If you need assistance with configuring Pylint or integrating it into your development workflow, feel free to ask!

[1]: https://pylint.pycqa.org/en/v2.13.9/whatsnew/changelog.html?utm_source=chatgpt.com "Pylint's ChangeLog — Pylint 2.13.9 documentation"
