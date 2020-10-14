To contribute to ModularHistory's development, follow the steps below.

### Find/create a card

All new tasks and issues should be added to the kanban board on GitHub:

https://github.com/ModularHistory/modularhistory/projects/1

### Create a branch

If you would like to contribute regularly to ModularHistory, you can request to be added to the repository members so that you can create branches without forking the project.  Otherwise, you can fork the project and then create a branch.

- ...
- ...
    - ...

### Make your changes

Run the setup script before working on any code changes:

```
./setup.sh
```

Then write your code.

Before running database migrations, create a db backup:
```
python manage.py dbbackup
```
### Run & write tests

After adding some code, run tests coverage to determine what needs to be tested:

```
invoke test
```

ModularHistory's tests are run with `coverage` (see https://coverage.readthedocs.io/en/coverage-5.2/), which should provide information about what tests are missing.  To view an HTML report of the coverage results, run the following:

```
coverage html
```

References:
* https://github.com/django-webtest/django-webtest

### Review your changes

Lint the code:

```
invoke lint
```