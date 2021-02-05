# Mission
ModularHistory's mission and purpose is to help people to learn about and understand history, view current events in their historical context, avoid errors of the past, and contribute to the future. To accomplish this purpose, our volunteers gather and organize historical information regarding the patterns of human moral, intellectual, and religious progress, highlighting the roles and contributions of scientists, scholars, philosophers, and religious leaders; gather and transcribe the contents of historical documents; contribute to our database of modularized historical information (historical occurrences, quotes, entities, sources, and related data); and make all gathered information accessible at ModularHistory.com.

ModularHistory is a 501(c)(3) nonprofit organization.

# Tech Stack
ModularHistory.com is a web application built with a tech stack including [Django](https://www.djangoproject.com/), [Next.js](https://nextjs.org/docs), [PostgreSQL](https://www.postgresql.org/), [Nginx](https://www.nginx.com/), and [Docker](https://www.docker.com/).

* [Django](https://www.djangoproject.com/), a Python web framework, powers ModularHistory's [back end](https://en.wikipedia.org/wiki/Front_end_and_back_end) and much of its current [front end](https://en.wikipedia.org/wiki/Front_end_and_back_end). Django is used to power the [API](https://en.wikipedia.org/wiki/API) that makes ModularHistory's data accessible to its front-end Next.js application (which powers interactive pages on the website).
* [Next.js](https://nextjs.org/docs), a [React](https://reactjs.org/) framework, is used for some of ModularHistory's interactive pages. ModularHistory's Nginx server determines whether to route a request to the Django server or the Next.js server. When the Next.js server receives requests, it in turn makes requests to ModularHistory's (Django) API to retrieve data. Eventually, when Django templates and JavaScript files are converted to JSX/TSX files, Next.js will power most of ModularHistory's front end.
* [PostgreSQL](https://www.postgresql.org/) is ModularHistory's database engine. Django interacts with the database.
* [Nginx](https://www.nginx.com/) is used as a reverse proxy to serve static files (JS, CSS, media files, etc.) and route other requests to ModularHistory's Django and Next.js servers.
* [Docker](https://www.docker.com/) and [Docker Compose](https://docs.docker.com/compose/) are used to reliably connect the processes that power ModularHistory, in both development and production environments.

# Contribution Guidelines
See [Contribution Guidelines](https://github.com/ModularHistory/modularhistory/wiki/Contribution-Guidelines).