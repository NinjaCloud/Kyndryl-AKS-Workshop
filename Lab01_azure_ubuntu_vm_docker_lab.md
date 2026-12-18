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

------------------------------------------------------------------------

## 12. Optional: Access an NGINX web server from a browser

This optional exercise demonstrates how a container can serve a web
page. Only do this if you are allowed to modify the VM's network
security rules.

### Step 1: Start NGINX and publish its port

On the VM, run:

``` bash
sudo docker run -d --name nginx-lab -p 8080:80 nginx
```

Explanation:

-   `-d`: Runs the container in the background.
-   `--name nginx-lab`: Assigns a name to the container.
-   `-p 8080:80`: Maps port 8080 on the VM to port 80 inside the
    container.
-   `nginx`: Uses the NGINX image.

### Step 2: Test NGINX from the VM

``` bash
curl http://localhost:8080
```

You should receive HTML output from the NGINX welcome page.

### Step 3: Allow inbound TCP port 8080 in Azure

1.  Open the VM in the Azure Portal.
2.  Select **Networking** or open its associated network security group
    (NSG).
3.  Add an inbound security rule with:
    -   Source: **My IP address** or another appropriately restricted
        source
    -   Source port ranges: `*`
    -   Destination: **Any**
    -   Service: **Custom**
    -   Destination port ranges: `8080`
    -   Protocol: **TCP**
    -   Action: **Allow**
    -   Priority: An unused priority, for example `310`
    -   Name: `Allow-HTTP-8080-Lab`
4.  Save the rule.

### Step 4: Open the web page

In your browser, visit:

``` text
http://<PUBLIC_IP>:8080
```

Replace `<PUBLIC_IP>` with the actual public IP of your VM. You should
see the NGINX welcome page.

> **Security note:** This is a temporary learning exercise. Restrict the
> rule to your own public IP, and remove the inbound rule and container
> when finished. Do not expose services publicly without understanding
> the security implications.

------------------------------------------------------------------------

## 13. Troubleshooting

### Issue 1: SSH connection timed out

Possible causes: - The VM is stopped or still starting. - The public IP
address is incorrect. - The NSG does not allow inbound TCP port 22. -
Your current public IP is not included in the allowed source range.

What to check: 1. Confirm that the VM is running. 2. Copy the current
public IP from the VM Overview page. 3. Check the VM's effective network
security rules or associated NSG inbound rules. 4. Confirm that TCP 22
is allowed from your current public IP.

### Issue 2: Permission denied while running Docker commands

If you see a Docker socket permission error, use `sudo`:

``` bash
sudo docker ps
```

This lab uses `sudo` for Docker commands so that you do not need to
change user permissions.

### Issue 3: Docker package cannot be found

Refresh the package index:

``` bash
sudo apt update
```

Check that the Docker repository file exists:

``` bash
cat /etc/apt/sources.list.d/docker.list
```

Confirm that the Ubuntu release is supported by Docker's official
repository and that the VM has internet connectivity.

### Issue 4: NGINX works inside the VM but not from your browser

Check each layer: 1. Confirm the container is running: `sudo docker ps`.
2. Confirm the port mapping: `sudo docker port nginx-lab`. 3. Test
locally: `curl http://localhost:8080`. 4. Check the Azure NSG inbound
rule for TCP 8080. 5. Confirm that the rule's source range includes your
current public IP.

------------------------------------------------------------------------

## 14. Lab tasks for students

Complete these tasks independently:

1.  Create a resource group named `rg-docker-practice`.
2.  Create an Ubuntu Server VM named `docker-student-vm`.
3.  Connect to the VM using SSH.
4.  Update Ubuntu packages.
5.  Install Docker Engine using the official Docker repository.
6.  Verify the Docker version.
7.  Run the `hello-world` container.
8.  Download the NGINX image.
9.  Run an NGINX container named `student-nginx` with host port `8081`
    mapped to container port `80`.
10. Verify the NGINX response using `curl http://localhost:8081`.
11. Stop and remove the container.

### Questions

1.  What is an Azure Resource Group?
2.  What is the purpose of an SSH key pair?
3.  What is the difference between a Docker image and a Docker
    container?
4.  Why do we use `sudo` with Docker commands in this lab?
5.  What does the `-d` option do in `docker run`?
6.  What is the purpose of port mapping in Docker?
7.  What is the difference between `docker ps` and `docker ps -a`?
8.  Why should SSH access be restricted to trusted IP addresses?

------------------------------------------------------------------------

## 15. Cleanup: Avoid unnecessary Azure charges

When the lab is complete:

1.  Stop and remove any containers you created, if desired:

``` bash
sudo docker rm -f nginx-lab
```

2.  Return to the Azure Portal.
3.  Open **Resource groups**.
4.  Select `rg-ubuntu-docker-lab`.
5.  Confirm that this is the lab resource group and that you do not need
    any of its resources.
6.  Select **Delete resource group**.
7.  Enter the resource group name when prompted and confirm deletion.

Deleting the resource group removes the VM and the other resources
created inside it. Make sure you do not store any important data in the
resource group before deleting it.

------------------------------------------------------------------------

## 16. Expected outcome

At the end of this lab, students should be able to:

-   Create an Ubuntu Linux VM from the Azure Portal.
-   Connect to an Azure Linux VM using SSH.
-   Update and manage Ubuntu packages.
-   Configure the official Docker APT repository.
-   Install and verify Docker Engine.
-   Download images and run containers.
-   Publish a container port and test a web application.
-   Identify basic Azure networking and Docker troubleshooting steps.

## Official references

-   [Create a Linux virtual machine in the Azure
    Portal](https://learn.microsoft.com/azure/virtual-machines/linux/quick-create-portal)
-   [Docker Engine installation on
    Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
-   [Docker post-installation steps for
    Linux](https://docs.docker.com/engine/install/linux-postinstall/)
