This page walks through some of the features of the OpenDXL Environment Console's Terminal.

[ ![](images/terminal.png)](images/terminal.png)

The terminal allows access to a **`bash`** shell for the purpose of executing commands and managing files within the OpenDXL environment.

### Root OpenDXL Directory

The directory **`/opendxl`** maps to the **`VOLUME`** location that was specified when the container was created (see [Configure Volume](Graphical-OpenDXL-Environment-Installation#configure-volume) for more details).

### Copy and Paste Operations

The following table details how to perform copy and paste operations in the terminal:

| Operating System | Copy | Paste |
|------------------|------|-------|
| Windows | **`CTRL+INSERT`** | **`SHIFT+INSERT`** |
| Mac | **`COMMAND+C`** | **`COMMAND+V`** |

### Docker Hostname Resolution

The OpenDXL Environment defines the explicit host name **`dockerhost`** (in `/etc/hosts`) that resolves to the host that is running the OpenDXL Environment container. 

This is especially useful for accessing other container's ports on the same host. For example, this host name could be used to resolve to the management port exposed by an [OpenDXL Broker](https://github.com/opendxl/opendxl-broker/) container. A common use case for this would be configuration provisioning of an OpenDXL Client (See [this example](Run-Client-Examples#provision-client-for-examples) for more information).

<img src="images/terminal.png" width="75px"/>



