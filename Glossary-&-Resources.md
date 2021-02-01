Use this page to learn about concepts and tools/technologies relevant to the development of the ModularHistory web app.

***

# Concepts

## Database
ModularHistory uses a [PostgreSQL](https://www.postgresql.org/) database to store its collections of historical occurrences, quotes, sources, etc. PostgreSQL (aka Postgres) databases are [relational](https://en.wikipedia.org/wiki/Relational_database).

## Object Relation Mapping (ORM)
An ORM is a code library that enables us to interact with a relational database using familiar object-oriented code (e.g., Python) rather than SQL. For a more detailed explanation, see [https://www.fullstackpython.com/object-relational-mappers-orms.html](https://www.fullstackpython.com/object-relational-mappers-orms.html).

Since ModularHistory's back end is powered by Django, we use the [Django ORM](https://github.com/ModularHistory/modularhistory/wiki/Glossary-%26-Resources/_edit#django-orm) to interact with ModularHistory's [PostgreSQL](https://github.com/ModularHistory/modularhistory/wiki/Glossary-%26-Resources/_edit#postgresql) database.

## Single Page Application (SPA)
https://medium.com/@NeotericEU/single-page-application-vs-multiple-page-application-2591588efe58

***

# Tools & Technologies

## Django
Django's [official documentation](https://www.djangoproject.com/start/) is excellent.

If you are new to Django, consider completing the [official tutorial](https://docs.djangoproject.com/en/3.1/intro/tutorial01/) to get a feel for how the Django framework works.

### Django models
https://docs.djangoproject.com/en/3.1/topics/db/
https://docs.djangoproject.com/en/3.1/#the-model-layer

### Django ORM
https://www.fullstackpython.com/django-orm.html

## PostgreSQL
[PostgreSQL](https://www.postgresql.org/), aka Postgres, is "the world's most advanced open-source relational database."

Generally, we don't have to deal with Postgres directly. We use the [Django ORM](https://github.com/ModularHistory/modularhistory/wiki/Glossary-%26-Resources/_edit#django-orm).

## Python
[Python](https://www.python.org/) is an object-oriented programming language. [Django](https://github.com/ModularHistory/modularhistory/wiki/Glossary-%26-Resources/_edit#django), the web framework used for ModularHistory's back end, is a Python web framework.

## React
Consider completing the [official tutorial](https://reactjs.org/tutorial/tutorial.html).

## Next.JS
NextJS is a React framework, so the syntax for everything is basically the same as vanilla React, but Next provides several useful features out of the box, including client-side routing and server-side rendering. I recommend completing their tutorial and then browsing the docs:
https://nextjs.org/learn/basics/create-nextjs-app
https://nextjs.org/docs/getting-started
