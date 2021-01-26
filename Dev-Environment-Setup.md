1. Install [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/).
2. Clone the modularhistory repository.
```
git clone https://github.com/ModularHistory/modularhistory.git
```
3. Run ModularHistory's setup script:
```
cd modularhistory && ./setup.sh
```
4. Create a .env file containing necessary environment variables (e.g., credentials).
```
invoke write-env-file
```
5. Spin everything up.
```
docker-compose up -d --build dev
```
6. Watch the container logs to make sure things are healthy.
```
docker-compose logs -f
```