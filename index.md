---
layout: default
title: "Docker! Docker! Docker! Solving the 'It worked on my laptop' problem."
date: 2026-11-28
---

Docker! Docker! Docker! Yeeey! A fun new challenge.

How many hands, devices, and coding fingers does it require to build and deploy an application? In this day and age, quite a number of experts are involved in the Development lifecycle.

Gloriah writes and tests the code on her laptop locally and pushes it for deployment. She's sure that everything is set and her hours of coffee, popcorns, and lack of sleep were worth it.

I'm on standby at the deployment phase and my feedback for her is, "Something's amiss Glo, the app just crashes when I launch it." Glo's like, "Mercy, I'm so sure everything's okay. I don't know what happened. Ilirun vipoa kwa lappy yangu jana."

Enters **Containers** (round of applause!👏👏👏).

## The Problem
So what was the problem? **Compatibility.**
Containers are the solution to such annoying setbacks. 

Different applications are built with different dependencies, libraries, and runtime versions. These dependencies are not the same for every device. In fact, we might have various applications within the same local machine that have different constitutions. 

Containers are designed as isolated processes on your machine that are independent of other processes. Each container packages all the dependencies needed to run successfully on another device once the set checks are met.

## Images and Registries
These dependencies come from what is called an **image**. While a container is live and running, an image is the blueprint of the application you want to run. It holds the different dependencies that make up the container.

The images are stored in a **registry**, and anyone with access can pull them. Specifically for Docker, we have **Docker Hub** (`docker.io`).

**Docker** is the toolset needed to run the container. Let's break it down further.
* *The Container:* The physical Jumia item you ordered placed in a box together with the manual, spare parts, and everything needed inside.
* *Docker:* The Jumia agent who processes everything regarding the package and the rider who delivers it.

## Containers vs. Virtual Machines
Docker is classified under **containerization** because all the containers sit on the local machine's operating system and share resources. This is different from **virtualization**, where each "fake machine" (Virtual Machine) has its own separate Guest OS linked to the Host OS through a hypervisor.

## Let's get our hands dirty!
Into the terminal we go! 

First of all, we have to figure out whether Docker is already installed in our system. It's always a safe bet to reference official installation documentation. In this case, (https://docs.docker.com/get-started/get-docker/).

Since this is my first try, I did not have it installed and proceeded to install.
![Docker installation output](1Dockerinstallation.png)

Now, we cannot assume that everything is intact. We have to confirm that Docker is actually running by running the command `sudo systemctl status docker`. This gives a detailed output with an **Active** status.
![Docker status check](2Dockerstatus.png) 

Let's then pass our regards 😂. Run the command `docker run hello-world` or invoke your powers by running `sudo docker run hello-world` to assume the root privilege. My docker is healthy. The printout confirms it, **"Hello from Docker!"**.

The output gives a detailed description of how docker executed the command. The image(hello world) did not exist locally in my machine. It was pulled from the registry, **Docker Hub**. However, we can download the image and store it locally in our machine using the command,`sudo docker run -it ubuntu bash`.
![Docker health and image check](3Dockerhealth&image.png)

Running this command automatically downloads the image if it didn't already exist locally and switches to the root user ID of the container.

## Let's investigate our environment. 🕵️‍
We need to have all the intel on the images that exist on the machine and professionally clean up before we close up shop for the day.


**List all the containers in my machine** using `sudo docker ps -a`. Here we inspect all the containers before deletion.
![Investigating Docker setup](4Investigate.png)

**Delete all unused Docker data to free up space** `sudo docker system prune -a -f` (`docker system prune` removes stopped containers, unused networks and unlabelled images, `-a` refers to all and `-f` bypasses the prompt that demands a confirmation before deletion is initiated).
**Verification of disk space being used by Docker after deletion** `sudo docker system df`.
![Cleanup](5Cleanup.png)


Done!

[Let's engage](https://github.com/atienomercy1920-glitch/Docker/discussions/2)



