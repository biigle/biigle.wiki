This is an example setup of a machine that should run BIIGLE. It is based on a clean install of Ubuntu 18.04 with the user `ubuntu`.

1. Run `sudo apt update && sudo apt upgrade`.

2. [Install Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/#set-up-the-repository). If you are in a cloud environment, add the respository like this so it is not deleted when a new machine is booted:
    ```shell
    echo "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list
    ```

3. Run `sudo usermod -a -G docker ubuntu` to add the ubuntu user to the docker group.

4. [Install Docker Compose](https://docs.docker.com/compose/install/#install-as-a-container) as a Docker container.

5. Upload this repository to the location where BIIGLE should run (e.g. `/mnt` or `/var/biigle`).

6. Follow the [installation instructions](https://github.com/biigle/distribution#installation).
