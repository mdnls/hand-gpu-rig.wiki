# Using the GPU Rig

**Table of Contents**
1. [Run a Jupyter Notebook in Docker](#run-a-jupyter-notebook-in-docker)
2. [Onboard a User](#onboard-a-user)
3. [Accessing the Storage Drive](#accessing-the-storage-drive)

## Run a Jupyter Notebook in Docker

First, ssh into the gpu rig: 

`ssh <user_name>@129.10.75.213`

Choose a port and start the server:

`start_docker <name> -p <port>:8888`

Once it's running, connect to the url:

`http://129.10.75.213:<port>`

From outside the container, you can access files inside the container at `~/<name>/`. By default, you can access `/mnt/storage/` from inside the container.

### Connecting for the First Time 

To connect to the server, you will first have to choose a port which is not already in use. The easiest way to check is to enter the URL in your browser, and see if a notebook server shows up. If not, that port is usually open.
 
Once a port is chosen, start the docker with the following command:
`start_docker <name> -p <port>:8888`

This command will output a long string, which is the Docker container ID. If this is your first time running the server, you will need the ID for authentication later.

Here is an example docker ID: 9ecea550e491cf1b9c1a91a4d3ed3565cb9ad3f789a7d370addd60af0a7acdd3.

Finally, connect to the Jupyter server with the following URL: `http://129.10.75.213:<port>`. 

On your first login, you will need to provide a token for authentication. You can find this token by inspecting the logs of the docker container as it starts:

`docker logs <container_id>`

This will show the startup script for the Jupyter Server, which will include a URL containing the token for the server.


**Additional Notes**:
- These instructions use a custom docker container, which automatically installs Pytorch/Tensorflow/Numpy etc and starts a notebook server.
  - If you need other packages, you can open a terminal within the Jupyter Notebook server and install packages with `conda install ...`.
  - You can explore for other docker containers on `https://hub.docker.com/search/?type=image`. 
- The `-p <host_port>:<guest_port>` can be used to expose ports in the docker container. For example, you may want to add `-p 6006:6006` to expose port `6006` for Tensorboard, or add `-p 8080:80` to run an http server, or etc.

## Onboard a User

Add the user account (*you will be prompted for an initial password*)

`sudo adduser <user_name>`


Give the user permissions to use sudo and docker:

`sudo usermod -aG sudo,docker <user_name>`


Expire the user password so that they have to pick their own:

`sudo passwd -e <user_name>`


**Additional notes**:
- Users do not usually have root access, and so they may not have permissions to execute some commands. Members of the sudo user group can use the `sudo` command in front of any other command to override a permission restrictions. *If instead you want to enforce permissions for a user, don't add them to the sudo group*: `sudo usermod -aG docker <user_name>`
- Adding this user account will also automatically enable ssh access.

## Accessing the Storage Drive

The server has an extra hard drive for storing large files which is located at the path `/mnt/storage/`. For organization, there are two subfolders: `data` and `models` - these should be used to store datasets and models, respectively. You are welcome to add other directories as needed.

For convenience, there are also two commands available to quickly move files into storage:
- `data-to-storage <file_name>` will move a file into the `data` folder.
- `model-to-storage <file_name>` will move a file into the `model` folder.

By default, containers started with `start_docker` will have `/mnt/storage/` bridged, so that data files can be accessed from within the container.