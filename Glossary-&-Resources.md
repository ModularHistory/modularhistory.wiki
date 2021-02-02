Use this page to learn about concepts and tools/technologies relevant to the development of the ModularHistory web app.

***

# Concepts

## Database
A database is a persistent collection of structured data controlled by a database management system (DBMS). Databases can be [relational](https://en.wikipedia.org/wiki/Relational_database) (using SQL) or [non-relational](https://en.wikipedia.org/wiki/NoSQL) (NoSQL). ModularHistory uses a [PostgreSQL](https://www.postgresql.org/) relational database to store its collections of historical occurrences, quotes, sources, etc.

## Model-View-Controller (MVC) pattern
[MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) is a software design pattern that divides program logic into three interconnected elements: models, views, and controllers.

### Models
Models define the program's data structure.

### Views
Views define how information is represented to consumers, e.g., in HTML or JSON responses to users/clients. They can be thought of as response templates.

Note: In the Django framework, views are referred to as "templates."

### Controllers
Controllers handle the application logic; they accept input/requests, perform whatever processing is needed, and use views to render the response that is delivered to the user/client.

Note: In the Django framework, controllers are (somewhat confusingly) referred to as "views."

## Object Relation Mapping (ORM)
An ORM is simply a code library that enables us to interact with a relational database using familiar object-oriented code (e.g., Python) rather than SQL. For a more detailed explanation, see [https://www.fullstackpython.com/object-relational-mappers-orms.html](https://www.fullstackpython.com/object-relational-mappers-orms.html). Since ModularHistory's back end is powered by Django, our application code uses the [Django ORM](https://github.com/ModularHistory/modularhistory/wiki/Glossary-%26-Resources/_edit#django-orm) to interact with ModularHistory's database. (So, we usually don't have to work with raw SQL.)

## Single Page Application (SPA)
A [single-page application](https://en.wikipedia.org/wiki/Single-page_application) (SPA) dynamically rewrites a single web page with new content from the web server, rather than loading entirely new pages. This generally improves page-load times and makes the app feel more like a native app than a traditional website. Examples of SPAs include GitHub, Facebook, and Google Maps: when you click internal links in these web apps, they use JavaScript to request new content and load that content onto the existing page, rather than requesting entirely new pages. Front-end JavaScript frameworks such as [React](https://github.com/ModularHistory/modularhistory/wiki/Glossary-%26-Resources/_edit#react) (which was developed by Facebook) are designed primarily to support single-page applications.

ModularHistory is in the process of being converted from a multi-page application (using pages rendered by Django) to a single-page application (using a page rendered by React, supported by a Django API).

For a longer explanation of single-page applications vs. multiple-page applications, see [https://medium.com/@NeotericEU/single-page-application-vs-multiple-page-application-2591588efe58](https://medium.com/@NeotericEU/single-page-application-vs-multiple-page-application-2591588efe58).

***

# Tools & Technologies

## Django
[Django](https://www.djangoproject.com/) is a popular Python web development framework. Its [official documentation](https://www.djangoproject.com/start/) is excellent.

Django follows [the MVC pattern](https://github.com/ModularHistory/modularhistory/wiki/Glossary-%26-Resources/_edit#model-view-controller-mvc-pattern), although it uses slightly different terminology: in Django, views are referred to as "templates," and controllers are referred to as "views."

ModularHistory's back end is built with Django.

If you are new to Django, consider completing the [official tutorial](https://docs.djangoproject.com/en/3.1/intro/tutorial01/) to get a feel for how the framework works.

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
