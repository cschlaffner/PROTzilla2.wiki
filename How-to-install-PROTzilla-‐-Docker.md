Please follow these steps to test the Docker container for the PROTzilla2 application.

## 1. Install Docker

First, ensure you have Docker installed on your machine. You can download Docker Desktop from the following link:

- [Download Docker Desktop](https://docs.docker.com/desktop/release-notes/)

Follow the installation instructions for your operating system.

##Instalation using executable

## Installation using Git

### 2. Clone the Repository

Open a terminal (or command prompt) and clone the repository from GitHub. Make sure to clone the branch specified:

```bash
git clone -b make-runnable-in-docker https://github.com/cschlaffner/PROTzilla2.git
```

Change directory to the cloned repository:

```bash
cd PROTzilla2
```

### 3. Build and Run the Docker Container

In the terminal, execute the following command to build and run the Docker container:

```bash
docker-compose up --build
```

This command will do the following:
- Build the Docker images specified in the `docker-compose.yml` file.
- Start the containers.

Note: The first time you run this command, it may take a few minutes to complete as it downloads and builds all necessary components.

## 4. Access the Application

Once the build and startup process is complete, you should be able to access the PROTzilla2 application in your web browser:

- Open your browser and go to [http://0.0.0.0:8000](http://0.0.0.0:8000)

You should see the PROTzilla2 application running as expected.

## Troubleshooting Tips

- **Docker Not Found**: If you get a "command not found" error for Docker or docker-compose, ensure Docker is properly installed and added to your system's PATH.
- **Port Conflicts**: If port 8000 is already in use, you may need to modify the `docker-compose.yml` file to use a different port.
- **Permission Issues**: On some systems, you may need to run Docker commands with `sudo`.

## Conclusion

Please verify that the application works as expected on your setup. If you encounter any issues, feel free to reach out for assistance. Your feedback will help ensure that the Docker setup works smoothly for everyone. Thank you for your cooperation!
```