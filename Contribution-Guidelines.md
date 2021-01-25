ModularHistory welcomes various forms of contribution, including:
* Reporting issues
* [Developing the software](https://github.com/ModularHistory/modularhistory/wiki/Contribution-Guidelines#reporting-issues)
* Managing site content

## Reporting issues
Issues with ModularHistory.com are tracked on its GitHub [Issues page](https://github.com/ModularHistory/modularhistory/issues). Before creating a new issue, first search the extant issues to make sure the issue has not already been reported. If the issue has already been reported, feel free to participate in the issue discussion. Otherwise, click the "New issue" button and describe the issue, including screenshots if possible.

## Software development
Work in progress can be tracked on ModularHistory's [public kanban board](https://github.com/ModularHistory/modularhistory/projects/1).

For instructions on setting up a development environment, see [Dev Environment Setup](https://github.com/ModularHistory/modularhistory/wiki/Dev-Environment-Setup).

### Create a branch off of `main`

To create branches without forking the project, you must be a repository member. Otherwise, you can fork the project and then create a branch.

**All development efforts should be associated with an [issue](https://github.com/ModularHistory/modularhistory/issues).** Your branch name should be in the following format: `XXX: brief summary` (with XXX being the issue number). For example, to create a branch for issue #234, involving Reactifying user authentication, you could use the following: 

```
git checkout main && git pull

git checkout -b '234: reactify user auth'
```

### Make your changes

* Keep your change set as succinct as possible (so that it is easy to review; so that it is easy to test and debug; and so that history can be tracked accurately).
    * Focus on [the issue](https://github.com/ModularHistory/modularhistory/issues). If you notice something else that should be fixed or improved, create a separate issue and add a `TODO: <link to issue>` comment above the problematic code.
* [Commit your changes periodically](https://sethrobertson.github.io/GitBestPractices/)!
* Before running database migrations, create a db backup: `python manage.py dbbackup`

### Run tests

After adding some code, run tests:

```
invoke test
```

ModularHistory's Python tests are run with [pytest](https://pytest.org/) and [Coverage.py](https://coverage.readthedocs.io/). Coverage.py provides information about what tests are missing (and need to be added). 

To view an HTML report of the coverage results, run the following:

```
coverage html
```

### Use code linters

Lint the code:

```
invoke lint
```

Fix any problems identified by the linters, then run tests again.

### Push your changes; create a pull request

Push your changes:

```
git push
```

The output from this command should include a link to create a pull request. When you create the pull request, add a comment to the pull request description saying `closes <issue#>`, e.g., `closes 234`. This comment will automatically cause the issue to be linked to your pull request, so that the issue is automatically closed after the pull request is approved and merged to the `main` branch.

To improve the odds of your pull request being reviewed quickly, you can tag one or more reviewers in a separate comment on the pull request (e.g., `@jacob`).

## Content management

Currently, only site administrators can directly update content. To suggest content changes, please [create an issue](https://github.com/ModularHistory/modularhistory/issues).