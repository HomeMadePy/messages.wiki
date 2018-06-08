## Thank you for your interest.  **All contributions are welcome!**

## Contributing Code and Docs
[![](https://messages-py.herokuapp.com/badge.svg)](https://messages-py.herokuapp.com)

Please join the [Messages Slack Team](https://messages-py.herokuapp.com/) to discuss adding to the project so duplicate work is not created by other contributors.

### Getting Started

- Fork the repository
- Install **messages** in **editable** (-e option) mode
- Install test dependencies
- Run unit tests and ensure all pass
    - Post a bug report if any fail
- Create a branch for your contributions
```shell
$ git clone https://github.com/trp07/messages.git
$ cd messages/
$ pip install -e .
$ pip install -r requirements-dev.txt
$ cd messages/tests
$ pytest -v
$ git branch "yourBranchName"
$ git checkout "yourBranchName"
```

### Style Guidelines

- [PEP8 Style Python Code](https://www.python.org/dev/peps/pep-0008/).
- Markdown for Documentation.


### Testing Guidelines

- Use pytest for unit test
- Use pytest-mock for mocking
- Use tox.
- All added features must be tested
- Ensure all tests pass before committing code
```shell
$ cd messages/tests
$ pytest -v
```
- Bug fixes must include added tests

### **Lastly, feel free to ask for help**!