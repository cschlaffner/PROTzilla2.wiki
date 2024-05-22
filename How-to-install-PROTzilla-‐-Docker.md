Please follow these steps to test the Docker container for the PROTzilla2 application.

## Install Docker

First, ensure you have Docker installed on your machine. You can download Docker Desktop from the following link:

- [Download Docker Desktop](https://docs.docker.com/desktop/release-notes/)

Follow the installation instructions for your operating system.

## Instalation using executable

### 1. Download and Extract Repository
   - Download the git repository from [PROTzilla GitHub page](https://github.com/cschlaffner/PROTzilla2/tree/make-runnable-in-docker) and extract the files into a folder.
![Picture4](https://github.com/cschlaffner/PROTzilla2/assets/82659152/221eba6a-d67d-43b7-9ba0-22d6ab112282)

### 2. Run Installation Script
   - Locate and execute `run_protzilla_docker.bat`.
   - Once the installation is completed, PROTzilla should start automatically in your default browser.


Note: The first time you run this skript, it may take a few minutes to complete as it downloads and builds all necessary components.

### 3. Access the Application

Once the build and startup process is complete, you should be able to access the PROTzilla2 application in your web browser:

- Open your browser and go to [http://localhost:8000/runs_v2/](http://localhost:8000/runs_v2/)

## Alternative installation using Git

### 1. Clone the Repository

1. Open a terminal (or command prompt) and clone the repository from GitHub. Make sure to clone the branch specified:

```bash
git clone -b make-runnable-in-docker https://github.com/cschlaffner/PROTzilla2.git
```

2. Change directory to the cloned repository:

```bash
cd PROTzilla2
```

### 2. Build and Run the Docker Container

1. In the terminal, execute the following command to build and run the Docker container:

```bash
docker-compose up --build
```

2. This command will do the following:
- Build the Docker images specified in the `docker-compose.yml` file.
- Start the containers.

Note: The first time you run this command, it may take a few minutes to complete as it downloads and builds all necessary components.

### 3. Access the Application

Once the build and startup process is complete, you should be able to access the PROTzilla2 application in your web browser:

- Open your browser and go to [http://localhost:8000/runs_v2/](http://localhost:8000/runs_v2/)

You should see the PROTzilla2 application running as expected.


## Troubleshooting Tips

- **Docker Not Found**: If you get a "command not found" error for Docker or docker-compose, ensure Docker is properly installed and added to your system's PATH.
- **Port Conflicts**: If port 8000 is already in use, you may need to modify the `docker-compose.yml` file to use a different port.
- **Permission Issues**: On some systems, you may need to run Docker commands with `sudo`.
