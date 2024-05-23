Please follow these steps to test the Docker container for the PROTzilla2 application.

## Install Docker

First, ensure you have Docker installed on your machine. You can download Docker Desktop from the following link:

- [Download Docker Desktop](https://docs.docker.com/desktop/release-notes/)

Follow the installation instructions for your operating system.

## Installation using executable

### Download and Extract Repository
   - Download the git repository from [PROTzilla GitHub page](https://github.com/cschlaffner/PROTzilla2/tree/dev) and extract the files into a folder.
![Picture5](https://github.com/cschlaffner/PROTzilla2/assets/82659152/a19a966d-8ed4-4aed-bc1d-9b7cc6594c6d)

Note: Docker installation works only on the dev branch in GitHub.

### Run Installation Script
   - Locate and execute `run_protzilla_docker.bat` for **Windows** and `run_protzilla_docker.sh` for **Mac and Linux based systems**.

Note: The first time you run this script, it may take a few minutes to complete as it downloads and builds all necessary components.

   - Once the installation is completed, PROTzilla should start automatically in your default browser.

Note: If the PROTzilla page doesn't load immediately, wait a few seconds and then try refreshing the page. It should load properly.

### How to Stop PROTzilla

You can stop PROTzilla using Docker's GUI (Graphical User Interface). Follow these steps:

   - Open Docker Desktop.
![image](https://github.com/cschlaffner/PROTzilla2/assets/82659152/c9426f64-2a5d-485b-8979-31ae2ffffb88)

   - Click on the stop button for the PROTzilla instance.
![Picture2](https://github.com/cschlaffner/PROTzilla2/assets/82659152/05721445-1cf4-495c-81f4-1b28c27693bf)

### How to Start PROTzilla After the Initial Installation
   You can start PROTzilla by running the same script used during the initial installation or by using Docker's GUI.

#### Starting PROTzilla Using Docker GUI
   - Open Docker Desktop.

![image](https://github.com/cschlaffner/PROTzilla2/assets/82659152/67bdcf18-6ac8-4cf9-9da8-c6bb933018f3)

    
  - Click on the start button for the PROTzilla instance and wait for a few seconds.

![Picture3](https://github.com/cschlaffner/PROTzilla2/assets/82659152/c552ec65-d401-4f43-8c72-5177bf1d4c24)

  - Once it has started, you can access PROTzilla by opening [http://localhost:8000/runs](http://localhost:8000/runs) in your browser. 

Note: If the PROTzilla page doesn't load immediately, wait a few seconds and then try refreshing the page. It should load properly.

## Alternative installation using Git

### Clone the Repository

1. Open a terminal (or command prompt) and clone the repository from GitHub. Make sure to clone the branch specified:

```bash
git clone -b dev https://github.com/cschlaffner/PROTzilla2.git
```

2. Change directory to the cloned repository:

```bash
cd PROTzilla2
```

### Build and Run the Docker Container

1. In the terminal, execute the following command to build and run the Docker container:

```bash
docker-compose up --build
```

2. This command will do the following:
- Build the Docker images specified in the `docker-compose.yml` file.
- Start the containers.

Note: The first time you run this command, it may take a few minutes to complete as it downloads and builds all necessary components.

### Access the Application

Once the build and startup process is complete, you should be able to access the PROTzilla2 application in your web browser:

- Open your browser and go to [http://localhost:8000/runs](http://localhost:8000/runs)

You should see the PROTzilla2 application running as expected.

Note: If the PROTzilla page doesn't load immediately, wait a few seconds and then try refreshing the page. It should load properly.

## Troubleshooting Tips

- **Docker Not Found**: If you get a "command not found" error for Docker or docker-compose, ensure Docker is properly installed and added to your system's PATH.
- **Port Conflicts**: If port 8000 is already in use, you may need to modify the `docker-compose.yml` file to use a different port.
- **Permission Issues**: On some systems, you may need to run Docker commands with `sudo`.
