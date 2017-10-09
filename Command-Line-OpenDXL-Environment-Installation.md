This page walks through the steps necessary to install the OpenDXL Environment using the Docker command line interface (CLI). 

## Create OpenDXL Root Directory

Prior to installing the OpenDXL Environment, create a root "opendxl" directory. This root directory will be common across OpenDXL application and clients. 

<a href="images/createopendxldir.png"><img src="images/createopendxldir.png" alt="" width="700px" height="330px"></a>

The structure should appear as follows:

```
opendxl\ 
```
> ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) **NOTE:** If you are using [Docker Toolbox for Windows](https://www.docker.com/products/docker-toolbox), this structure must be created under the current user's directory within the Windows "Users" directory.
>
> For example: `C:\Users\myuser\opendxl`

## Create Docker Container

The next step is to execute the Docker `run` command to create the OpenDXL Environment container.

### Run Command Structure

The structure of the Docker `run` command line is as follows:

```
docker run -d --name <container-name> -p <host-console-port>:8000 -v <opendxl-root-dir>:/opendxl opendxl/opendxl-environment
```

The parameters are as follows:

| Name  | Recommended | Description |
|-------|-------------|-------------|
| container&#x2011;name | opendxl&#x2011;environment | The name to associate with the OpenDXL Environment container that is being created. |
| host&#x2011;console&#x2011;port | 8000 | The port used to access the OpenDXL Environment Console via the host system. |
| opendxl&#x2011;root&#x2011;dir | The folder created [previously](#create-opendxl-root-directory). | The OpenDXL root directory that will contain OpenDXL applications and clients.<br><br>![#f03c15](https://placehold.it/15/f03c15/000000?text=+) **NOTE:** Windows paths must be transformed when being passed via the `VOLUME` (`-v`) argument.<br><br>Back slashes must be changed to forward slashes. The drive letter and colon should be changed from "`<drive-letter>:`" to "`/<drive-letter-lowercase>/`".<br><br>For example: `/c/Users/myuser/opendxl` |

### Example Run Command

The following is an example of a Docker `run` command for a Windows host system:

```
docker run -d --name opendxl-environment -p 8000:8000 -v /c/Users/myuser/opendxl:/opendxl opendxl/opendxl-environment
```
### Example Run Command Output

If the command is successful, the output should appear similar to the following:

`
e5f3253680ea2f55e28a11bba386e268d7b3529d99c8bf2a200d849fcc31b867
`

## Validate installation

At this point, the OpenDXL Environment container should be running. To validate that it is running successfully, execute the Docker `ps` command (list containers command).

### Execute List Containers Command

Use the following command to list that status of the currently running containers:

`docker ps`

### Example List Containers Output

The output of the list containers command should look similar to the following:

```
CONTAINER ID        IMAGE                         COMMAND                  CREATED              STATUS              PORTS                                            NAMES
c2b26ba4ba52        opendxl/opendxl-environment   "cloudcmd"               About a minute ago   Up About a minute   0.0.0.0:8000->8000/tcp                           opendxl-environment
```

Ensure that the container named "opendxl-environment" (the name specified when creating the container) has a status of running (up).

## OpenDXL Environment Console

To confirm that the environment console is running correctly, open a browser and navigate to the IP address and port (8000) of the console. 

To determine the host IP address execute the following Docker command:

`docker-machine ip`

The output should appear similar to the following:

`192.168.99.100`

<a href="images/console.png"><img src="images/console.png" alt="" width="700px" height="567px"></a>

The browser should display the environment console as shown above. See the [Environment Console Documentation](Console-Overview) for more information on using the console.


