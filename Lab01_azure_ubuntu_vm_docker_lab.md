# Lab: Create an Ubuntu Virtual Machine on Azure and Install Docker

## 1. Lab overview

**Objective:** Create an Ubuntu Linux virtual machine (VM) using the
Azure Portal, connect to it through SSH, install Docker Engine, and
verify that Docker is working by running a test container.

**Estimated time:** 45--60 minutes

**Prerequisites:** - An active Azure subscription with permission to
create resources. - A web browser and internet connection. - Basic
familiarity with virtual machines and Linux commands.

**What you will build:**

-   One Azure Resource Group.
-   One Ubuntu Server virtual machine.
-   One SSH connection to the VM.
-   Docker Engine installed and tested on Ubuntu.

> **Cost reminder:** Azure VMs and related resources can incur charges.
> Use a small VM size suitable for a practice lab, stop/deallocate the
> VM when you finish, and delete the resource group if you no longer
> need the resources.

------------------------------------------------------------------------

## 2. Create a resource group

A resource group is a logical container used to organize Azure
resources.

1.  Sign in to the [Azure Portal](https://portal.azure.com/).
2.  In the search bar at the top, search for **Resource groups**.
3.  Select **Resource groups**, then select **Create**.
4.  Enter the following details:

  Setting          Value
  ---------------- --------------------------------
  Subscription     Select your Azure subscription
  Resource group   `rg-ubuntu-docker-lab`
  Region           Select a nearby Azure region

5.  Select **Review + create**.
6.  After validation succeeds, select **Create**.
7.  Open the resource group and confirm that it has been created.

**Checkpoint:** The resource group `rg-ubuntu-docker-lab` should appear
in the Resource groups list.

------------------------------------------------------------------------

## 3. Create an Ubuntu virtual machine

1.  In the Azure Portal search bar, search for **Virtual machines**.
2.  Open **Virtual machines** and select **Create \> Azure virtual
    machine**.
3.  On the **Basics** tab, configure the following settings.

### 3.1 Basics tab

  -----------------------------------------------------------------------
  Setting                             Suggested value
  ----------------------------------- -----------------------------------
  Subscription                        Select your subscription

  Resource group                      `rg-ubuntu-docker-lab`

  Virtual machine name                `ubuntu-docker-vm`

  Region                              Same region as the resource group

  Availability options                No infrastructure redundancy
                                      required for this lab

  Security type                       Leave the portal's suitable default

  Image                               Ubuntu Server 24.04 LTS

  VM architecture                     x64

  Size                                A small, low-cost size such as
                                      Standard_B1s, if available and
                                      sufficient

  Authentication type                 SSH public key

  Username                            `azureuser`

  SSH public key source               Generate new key pair

  Key pair name                       `ubuntu-docker-key`
  -----------------------------------------------------------------------

> **Note:** Available VM sizes and prices depend on your subscription,
> region, and quota. Choose a supported low-cost size. If the selected
> size is unavailable, choose another small general-purpose size.

4.  Under **Inbound port rules**, select:

    -   Public inbound ports: **Allow selected ports**
    -   Select inbound ports: **SSH (22)**

    SSH is required to connect to the Linux VM. Do not open additional
    ports unless your lab specifically requires them.

5.  Select **Next: Disks**. Keep the default OS disk settings for this
    practice lab.

6.  Select **Next: Networking**. Review the virtual network, subnet,
    public IP, and network security group settings. The portal can
    create these automatically.

7.  Confirm that inbound SSH (TCP 22) is allowed. Avoid allowing SSH
    from the entire internet in a production environment. For a safer
    setup, restrict the source to your own public IP address where
    possible.

8.  Keep the remaining settings at their defaults unless your
    environment requires changes.

9.  Select **Review + create**.

10. Review the configuration and select **Create**.

11. If prompted, download and save the private key file. Keep it secure;
    Azure does not provide the private key again.

12. Wait until the deployment is complete.

13. Select **Go to resource**.

**Checkpoint:** The VM overview page should show the VM name and its
running status after startup.

------------------------------------------------------------------------

## 4. Find the VM's public IP address

1.  Open `ubuntu-docker-vm` in the Azure Portal.
2.  On the **Overview** page, locate **Public IP address**.
3.  Copy the public IP address. You will use it to connect through SSH.

Example format:

``` text
20.XX.XX.XX
```

The address above is only an example. Use the actual IP address
displayed for your VM.

------------------------------------------------------------------------

## 5. Connect to the Ubuntu VM using SSH

You can connect from Windows PowerShell, Windows Terminal, macOS
Terminal, or a Linux terminal.

### 5.1 Windows connection

1.  Open the folder where you downloaded the SSH private key.
2.  Open PowerShell in that folder.
3.  Run the following command, replacing the IP address and key filename
    with your actual values:

``` powershell
ssh -i .\ubuntu-docker-key.pem azureuser@<PUBLIC_IP>
```

If your key was downloaded with a different filename or saved in another
folder, update the path accordingly.

4.  The first time you connect, SSH may ask whether you trust the host.
    Type:

``` text
yes
```

5.  You should now see an Ubuntu terminal prompt.

### 5.2 macOS or Linux connection

Set restrictive permissions on the private key and connect:

``` bash
chmod 400 ubuntu-docker-key.pem
ssh -i ubuntu-docker-key.pem azureuser@<PUBLIC_IP>
```

**Checkpoint:** You should be logged in to the Ubuntu VM. Run:

``` bash
whoami
hostname
lsb_release -a
```

Expected observations: - `whoami` displays `azureuser`. - `hostname`
displays the VM's host name. - `lsb_release -a` displays Ubuntu release
information.

------------------------------------------------------------------------

## 6. Update Ubuntu packages

Before installing Docker, update the package index and install available
updates.

``` bash
sudo apt update
sudo apt upgrade -y
```

What these commands do:

-   `sudo`: Runs a command with administrator privileges.
-   `apt update`: Refreshes the list of available packages.
-   `apt upgrade -y`: Installs available package updates and
    automatically confirms the prompt.

Install packages needed to download and verify Docker's repository key:

``` bash
sudo apt install -y ca-certificates curl
```

------------------------------------------------------------------------

## 7. Add the official Docker repository

For this lab, install Docker Engine from Docker's official Ubuntu
package repository.

### Step 1: Create a directory for repository keys

``` bash
sudo install -m 0755 -d /etc/apt/keyrings
```

### Step 2: Download Docker's official GPG key

``` bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
```

Make the key readable by the package manager:

``` bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### Step 3: Add the Docker repository

``` bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo ${UBUNTU_CODENAME:-$VERSION_CODENAME}) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Step 4: Refresh the package index

``` bash
sudo apt update
```

**Explanation:** The repository tells Ubuntu where to download official
Docker packages from. The GPG key allows APT to verify that the packages
are signed by the expected publisher.

------------------------------------------------------------------------

## 8. Install Docker Engine

Run the following command to install Docker Engine, the Docker CLI,
containerd, Buildx, and the Docker Compose plugin:

``` bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Check the Docker service status:

``` bash
sudo systemctl status docker
```

If the output shows the service is active, Docker is running. Press `q`
to exit the status screen.

If Docker is not running, start it and configure it to start
automatically after a reboot:

``` bash
sudo systemctl enable --now docker
```

Check the installed Docker version:

``` bash
sudo docker --version
```

Check the service again:

``` bash
sudo systemctl is-active docker
```

Expected output:

``` text
active
```

------------------------------------------------------------------------

## 9. Run your first Docker container

Run the official Hello World test image:

``` bash
sudo docker run hello-world
```

What happens when you run this command?

1.  Docker checks whether the `hello-world` image is available locally.
2.  If it is not available, Docker downloads it from a container
    registry.
3.  Docker creates and starts a container from the image.
4.  The container prints a success message and exits.

Look for a message similar to:

``` text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

**Checkpoint:** If you see the success message, Docker Engine is
installed and can run containers.

------------------------------------------------------------------------

## 10. Run an Ubuntu container interactively

Now run a container based on the Ubuntu image:

``` bash
sudo docker run -it ubuntu:24.04 bash
```

Inside the container, run:

``` bash
cat /etc/os-release
hostname
```

You are now working inside an Ubuntu container. Notice that this is
separate from the Azure Ubuntu VM operating system.

Exit the container shell:

``` bash
exit
```

------------------------------------------------------------------------

## 11. Explore basic Docker commands

Run these commands on the Azure VM terminal, not inside the container.

  --------------------------------------------------------------------------------
  Command                                      Purpose
  -------------------------------------------- -----------------------------------
  `sudo docker images`                         Lists images downloaded to the VM

  `sudo docker ps`                             Lists running containers

  `sudo docker ps -a`                          Lists all containers, including
                                               stopped ones

  `sudo docker pull nginx`                     Downloads the NGINX image

  `sudo docker run -d --name web-test nginx`   Starts an NGINX container in the
                                               background

  `sudo docker logs web-test`                  Displays container logs

  `sudo docker stop web-test`                  Stops the container

  `sudo docker start web-test`                 Starts the stopped container

  `sudo docker rm -f web-test`                 Removes the container

  `sudo docker rmi nginx`                      Removes the NGINX image, if no
                                               remaining container uses it
  --------------------------------------------------------------------------------

Try the commands one by one and observe the output.


    Linux](https://docs.docker.com/engine/install/linux-postinstall/)
