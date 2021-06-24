Docker is probably the easiest way to install ClearCloud.

1. [Install Docker](https://docs.docker.com/engine/install/)
2. Find your desired version on [Docker Hub](https://hub.docker.com/r/tocabi/clearcloud/tags?page=1&ordering=last_updated)
3. Create a `docker-compose.yml` file:
    ```yml
    version: '3.7'

    services:
      clearcloud:
        # Replace the version number below with the version you wish to run
        image: tocabi/clearcloud:YOUR-VERSION-HERE
        ports:
          # Here we expose clearcloud on port 5555
          - 5555:5555
        volumes:
          # We create a volume for you files
          - /path/to/your/media:/libraries
        environment:
          POSTGRES_HOST: database
          POSTGRES_DB: clearcloud
          POSTGRES_USER: clearcloud
          POSTGRES_PASSWORD: "change me to a secure password"
      database:
        image: library/postgres:13
        volumes:
          # We need to store the database files somewhere
          - /path/to/your/database/storage:/var/lib/postgresql/data
        environment:
          POSTGRES_DB: clearcloud
          POSTGRES_USER: clearcloud
          POSTGRES_PASSWORD: "change me to a secure password"
    ```
4. Run `docker compose up -d` to start the stack
5. Open clearcloud on http://localhost:5555 or http://<your-server-ip>:5555