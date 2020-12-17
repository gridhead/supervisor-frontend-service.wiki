Docker Compose can help installing the project easily on devices with obscure system architectures so this method is highly recommended.

1. Firstly, clone the repository to your local storage and navigate into the said location.
2. The default **`Dockerfile`** looks like this.
    ```
    FROM golang:alpine
    COPY . .
    EXPOSE 9696
    CMD ["go", "run", "main.go", "-port", "9696"]
    ```
3. The default **`docker-compose.yml`** looks like this.
    ```
    services:
      svfrontend:
        build: .
        ports:
          - "9696:9696"
    ```
4. Go ahead and change the port number and IP version to your liking. Read through the other pages of the Wiki to take an informed decision regarding the same.
5. When done with tweaking these files, start the service by executing the following command.
    ```
    $ docker-compose up --build
    ```
