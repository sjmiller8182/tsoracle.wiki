# Contributing Code

While in initial development, this project is restricted to the core developers.


## How to Contribute

**1. Pick an issue**

Pick an [issue from the list](https://github.com/sjmiller8182/tsoracle/issues) in an active project with no one assigned to it.
Assign yourself to the issue.

**2. Develop on a branch**

Create a branch to work on the issue.
Perform all work in this branch.

To help keep track of what branches are used for, use the following patterns:

* Feature additions: `feature/<feature_name>-#<issue_number>`
* Bugfix pattern: `bugfix/<bug_name>-#<issue_number>`

**3. Pull Request to `master`**

When your code is complete, start a pull request to master to trigger a review for integration.

## Pull Request Checklist

**1. Use a helpful title in the pull request**

Your title should summarize the pull request.
Additionally, include the issue number(s) in the title of the pull request.

**2. Make sure code passes tests**

Running tests with `pytest` is recommended. 
Use the following to run all tests:

```bash
$ pytest tests/
```

**3. Make sure code is properly commented and documented**

This project uses [`numpydoc`](https://numpydoc.readthedocs.io/en/latest/format.html) for documentation.

**4. Provide tests for your code**

Tests should be provided for all enhancements and bugfixes.
Test help provide some confidence that new features do not break existing code and that bugs will not be reintroduced.
Note: for bugfix tests, verify that the test fails on the current state of master and passes with the bugfix.

**5. Make sure there are no PEP8 violations**

It is recommended to use [`pylint`](https://www.pylint.org/) to check for PEP8 issues. 
Additionally, `pylint` can be integrated into vscode.
