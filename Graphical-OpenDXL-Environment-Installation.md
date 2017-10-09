This page walks through the steps necessary to install the OpenDXL Environment using the Docker Kitematic Graphical User Interface. 

## Create OpenDXL Root Directory

Prior to installing the OpenDXL Environment, create a root "opendxl" directory. This root directory will be common across OpenDXL application and clients. 

<a href="images/createopendxldir.png"><img src="images/createopendxldir.png" alt="" width="700" height="330"/></a>

The structure should appear as follows:

```
opendxl\ 
```
> ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) **NOTE:** If you are using [Docker Toolbox for Windows](https://www.docker.com/products/docker-toolbox), this structure must be created under the current user's directory within the Windows "Users" directory.
>
> For example: `C:\Users\myuser\opendxl`

## Create Docker Container

The next step is to pull the OpenDXL Environment Docker image from Docker Hub and create a local container. 

<a href="images/kitematic1.png"><img src="images/kitematic1.png" alt="" width="700" height="471"/></a>

Type "opendxl-environment" in the search field as shown above. If the search field is not currently being displayed, click the **`+ NEW`** button in the upper-left corner of the interface and then type in the search string.

Click the **`CREATE`** button for the `opendxl\opendxl-environment` Docker image as shown above. The Docker image will be downloaded and a local container will be created.

## Configure Container Ports

When a container is created via Kitematic it dynamically selects available ports on the Docker host system to map to the ports being exposed by the container.

<a href="images/kitematic2.png"><img src="images/kitematic2.png" alt="" width="700" height="471"></a>

In this step, the container will be edited to have a specific port assigned from the host to the container. To initiate editing of the container's settings, click on the **`Settings`** tab as shown in the screen shot above.

<a href="images/kitematic3.png"><img src="images/kitematic3.png" alt="" width="700" height="471"></a>

Next, click on the **`Hostname/Ports`** sub-tab within the container's settings as shown above. The ports that are exposed from the container are listed along with the currently mapped IP address and port from the host system. Click on the port for the host and switch its values to match the container port value (8000) as shown above.

After the port has been updated, click the **`Save`** button to persist the change.

## Configure Volume

When a container is created via Kitematic it will dynamically select a location for the OpenDXL Environment `VOLUME`. The OpenDXL Environment `VOLUME` will contain OpenDXL applications and clients.

In this step, the container will be edited to map its `VOLUME` to the `opendxl` folder that was created [previously](#create-opendxl-root-directory).

<a href="images/kitematic4.png"><img src="images/kitematic4.png" alt="" width="700" height="471"></a>

To initiate editing of the container's `VOLUME`, click on the **`Volumes`** sub-tab within the container's settings as shown above. Click on the **`CHANGE`** button and select the `opendxl` folder that was created previously.

Once the local folder has been assigned to the `VOLUME` the container will automatically be restarted and the selected `opendxl` folder will be mapped to `/opendxl` within the Docker container.

## Validate installation

At this point, the OpenDXL Environment has been configured and should be running. 

<a href="images/kitematic5.png"><img src="images/kitematic5.png" alt="" width="700" height="471"></a>

To validate that the OpenDXL Environment is running successfully, click on the **`Home`** tab as shown in the screen shot above. Confirm that no errors exist within the **`CONTAINER LOGS`** portion the Kitematic interface.

## OpenDXL Broker Management Console

To confirm that the environment console is running correctly, open a browser and navigate to the IP address and port (8000) of the console. To determine the IP address and port refer to the **`PUBLISHED IP:PORT`** portion of the Kitematic interface within the  **`Hostname/Ports`** sub-tab of **`Settings`** (see [Configure Container Ports](#configure-container-ports) section above).

<a href="images/console.png"><img src="images/console.png" alt="" width="700" height="567"></a>
[ ![](images/console.png) ](images/console.png)

The browser should display the environment console as shown above. See the [Environment Console Documentation](Console-Overview) for more information on using the console.
