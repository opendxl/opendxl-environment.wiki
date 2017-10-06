This tutorial will walk through the steps required to run the [OpenDXL Python Client](https://github.com/opendxl/opendxl-client-python) examples within the OpenDXL Environment.

### Prerequisites

* The OpenDXL Environment has been [installed](Installation) and is running.
* The [OpenDXL Environment Console](Console-Overview) is accessible.
* One of the following is available for connecting to:
  * [OpenDXL Broker](https://github.com/opendxl/opendxl-broker)
  * ePO-Managed DXL Fabric with DXL Brokers and DXL ePO Extensions (4.0 or later)

### Copy and Paste

Throughout this tutorial commands will be pasted into the OpenDXL Environment terminal. The following table details how to perform paste operations within the terminal:

| Operating System |  Paste |
|------------------|--------|
| Windows |  **`SHIFT+INSERT`** |
| Mac | **`COMMAND+V`** |

### Connect to Environment Console

The first step is to connect to the OpenDXL Environment Console as shown below.

[ ![](images/tut1.png)](images/tut1.png)

Next, click on the **`Terminal`** button as shown above to display a [terminal](Terminal) for the environment.

### Change to `/opendxl` directory

Next, type the following command to switch to the **`/opendxl`** root directory.

```
cd /opendxl
```

The output should appear as follows:

[ ![](images/tut2.png)](images/tut2.png)

### Clone OpenDXL Python Client GitHub Repository

In this step, a local clone of the [OpenDXL Python Client](https://github.com/opendxl/opendxl-client-python) GitHub repository will be created. This repository contains the examples that will be run in the subsequent steps of this tutorial.

To clone the repository execute the following command:

```
git clone https://github.com/opendxl/opendxl-client-python.git
```

The output should appear as follows:

[ ![](images/tut3.png)](images/tut3.png)

### Provision Client for Examples

The next step is to provision the OpenDXL client that will be used to run the examples that are included with the cloned OpenDXL Python Client repository. The OpenDXL Client that is included as part of the OpenDXL Environment will be used to provision the client.

The command to perform provisioning of the client has the following format:

```
python -m dxlclient provisionconfig <client-config-dir> <provision-server> <cert-common-name>
```

The parameters are as follows:

| Name  | Value | Description |
|-------|-------|-------------|
| client&#x2011;config&#x2011;dir | `opendxl-client-python/examples` | The directory to contain the results of the provisioning operation. This directory will include the certificate and related private key, information about the broker(s) to connect to, etc. |
| host&#x2011;console&#x2011;port | 8000 | The port used to access the OpenDXL Environment Console via the host system. |
| opendxl&#x2011;root&#x2011;dir | The folder created [previously](#create-opendxl-root-directory). | The OpenDXL root directory that will contain OpenDXL applications and clients.<br><br>![#f03c15](https://placehold.it/15/f03c15/000000?text=+) **NOTE:** Windows paths must be transformed when being passed via the `VOLUME` (`-v`) argument.<br><br>Back slashes must be changed to forward slashes. The drive letter and colon should be changed from "`<drive-letter>:`" to "`/<drive-letter-lowercase>/`".<br><br>For example: `/c/Users/myuser/opendxl` |

