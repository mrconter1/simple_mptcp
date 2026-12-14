# simple_mptcp

This repository contains installation scripts and essential documentation for setting up a basic [Mininet](https://github.com/mininet/mininet) topology that utilizes [MPTCPv**1**](https://github.com/multipath-tcp/mptcp_net-next), built directly from the source code.

## Topology

![image](https://user-images.githubusercontent.com/32551374/227388394-631b94c1-bd23-4881-8d55-775c8ba6cbee.png)

## Setup Instructions

Follow these steps to set up the simple MPTCP environment:

1. Clone the repository:
```bash
git clone https://github.com/mrconter1/simple_mptcp/
```

2. Run the setup script from the `setup` folder (it was written for Ubuntu 22.10 and builds a kernel, which takes a while). It clones and builds iproute2 and the MPTCP kernel in the folder above the one you run it from. You can also follow the script manually if preferred:
```bash
cd simple_mptcp/setup
sudo bash setup.sh
```

3. Reboot your computer after the successful execution of the script.

4. Choose the newly installed kernel under _Advanced options for ubuntu_, `>= 6.3.0-rc2+`, in the GRUB menu during boot

5. Check that you have booted the new kernel with `uname -r`:
```
6.3.0-rc2+
```

6. Verify that the new MPTCP kernel has been installed correctly by running the check from the repository root:
```bash
cd simple_mptcp
sudo python3 setup/verify_installation.py
```

### Expected output
```
--- Testing single path ---
net.mptcp.enabled = 0
Creating socket...
Using tcp...
Connecting to server...
Receiving data...
Total time: 8.971327304840088 seconds
Amount bytes received: 100000000 bytes
Actual throughput: 89.17 Mbps

--- Testing multipath ---
net.mptcp.enabled = 1
Creating socket...
Using mptcp...
Connecting to server...
Receiving data...
Total time: 5.12033486366272 seconds
Amount bytes received: 100000000 bytes
Actual throughput: 156.24 Mbps

MPTCP is working!
```

After completing these steps, you should have a functional Mininet topology with MPTCPv**1** support.

## Components Overview

### setup/verify_installation.py

Creates and configures the Mininet network, runs _server.py_ on the h2 node and then _client.py_ on the h1 node, once with plain TCP and once with MPTCP.

### mptcp_test_runner.py

Runs a sweep of experiments over transfer sizes and the bandwidth and delay of both paths, comparing TCP with MPTCP, and writes the results to `data.csv` (`sudo python3 mptcp_test_runner.py` from the repository root).

### visualizer.py

A small Flask page that shows `data.csv` as a colour-coded table (`python3 visualizer.py`, needs `flask` and `pandas`).

### networking/server.py

This file sets up a server that attempts to open an MPTCP socket and listens for incoming connections. Once a connection is established with a client, the server sends 100 MB of data as a response.

### networking/client.py

The client script is designed to connect to the server and prepare to receive 100 MB of data. It measures and reports the data transfer characteristics during the process.

### setup/setup.sh

The setup script provides developers a convenient way to create an environment for using a custom-built MPTCPv1 kernel. It performs the following tasks:

* Installs required tools and build dependencies
* Compiles and sets up the latest versions of [iproute2](https://github.com/shemminger/iproute2) and [MPTCPv1](https://github.com/multipath-tcp/mptcp_net-next)
* Activates the GRUB menu and configures GRUB to default to the most recently booted kernel

## Reporting Issues

Please do not hesitate to open an issue if you encounter **any** problems.
