# Image Vs Container
Image is the binaries and libraries of an application and Container is running instances of the image. A single image can have multiple containers running

## Run first docker container
Spin up a latest version of Nginx container using
`docker container run --publish 80:80 nginx
`
### Further explanation of the command
`docker container run` docker {management command} {sub-command}. If you have already went through docker commands page then you might have noticed docker provides two sets of commands one is on management side and other is the operation to be performed.

In this case we wanted to run a container so we picked up container from management and run from the sub-command list of the docker.

--publish is to forward the traffic from 80 Port of the host to 80 port of the container

nginx -> Which application I want to run. After getting this attribute docker client looks for nginx image in the host and if it is not able to find then it downloads the image from docker hub and then run the container from this image

### Observation
1. Open a browser and fire http://localhost/ You will be able to get the home page of nginx
2. Refresh the browser and look into the terminal you will be able to see the logs as below
<pre>172.17.0.1 - - [23/Jun/2020:06:20:53 +0000] &quot;GET / HTTP/1.1&quot; 304 0 &quot;-&quot; &quot;Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:77.0) Gecko/20100101 Firefox/77.0&quot; &quot;-&quot;
172.17.0.1 - - [23/Jun/2020:06:20:53 +0000] &quot;GET / HTTP/1.1&quot; 304 0 &quot;-&quot; &quot;Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:77.0) Gecko/20100101 Firefox/77.0&quot; &quot;-&quot;
172.17.0.1 - - [23/Jun/2020:06:20:54 +0000] &quot;GET / HTTP/1.1&quot; 304 0 &quot;-&quot; &quot;Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:77.0) Gecko/20100101 Firefox/77.0&quot; &quot;-&quot;
172.17.0.1 - - [23/Jun/2020:06:20:54 +0000] &quot;GET / HTTP/1.1&quot; 304 0 &quot;-&quot; &quot;Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:77.0) Gecko/20100101 Firefox/77.0&quot; &quot;-&quot;
172.17.0.1 - - [23/Jun/2020:06:20:55 +0000] &quot;GET / HTTP/1.1&quot; 304 0 &quot;-&quot; &quot;Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:77.0) Gecko/20100101 Firefox/77.0&quot; &quot;-&quot;
172.17.0.1 - - [23/Jun/2020:06:20:56 +0000] &quot;GET / HTTP/1.1&quot; 304 0 &quot;-&quot; &quot;Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:77.0) Gecko/20100101 Firefox/77.0&quot; &quot;-&quot;

</pre>
3. You will be not able to run any command on terminal as the container is running in the foreground. You won't be able to see the nginx home page as we came out of the terminal the container stopped

### Running docker container in background
`docker container run --publish 80:80 --detach nginx` command will return a unique string (containerId)

<pre>^C<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run --publish 80:80 --detach nginx
a614c7d47659021599be552f4ba31d01e575202c825642ee3a5647f2158dce62
</pre>

Open a browser and fire http://localhost/ You will be able to get the home page of nginx

### Listing out containers running on the host
`docker container ls` will list you all running containers
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                NAMES
a614c7d47659        nginx               &quot;/docker-entrypoint.…&quot;   6 minutes ago       Up 6 minutes        0.0.0.0:80-&gt;80/tcp   laughing_newton
</pre>

Lets look into above output 
Container Id: Unique String for container
Image: The Image on which the container is running
Command: Entry point of the container
Created: When the container was created
Status: Current status of the container
Ports: Port forwarding details
Name : Name of the container(If not provided docker engine will generate random names)

### Listing all containers on the host
`docker container ls -a` it will list all the containers on the host

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                      PORTS                NAMES
a614c7d47659        nginx               &quot;/docker-entrypoint.…&quot;   17 minutes ago      Up 17 minutes               0.0.0.0:80-&gt;80/tcp   laughing_newton
7a1e826a9a25        nginx               &quot;/docker-entrypoint.…&quot;   54 minutes ago      Exited (0) 28 minutes ago                        stoic_sutherland
</pre>

### Running container with a specific name
Above we saw the container name is randomly generated, If we want the specific container name we need to provide name as an attribute in docker container run command `docker container run --publish 80:80 --detach --name {SpecicNameofContainer} nginx
`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run --publish 80:80 --detach --name myNginxServer nginx
5e7ca2dd2717f4a8e91f4bdfbbb602f73617f0787702e53aa8f7eb13dc92ec0d
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                      PORTS                NAMES
5e7ca2dd2717        nginx               &quot;/docker-entrypoint.…&quot;   13 seconds ago      Up 12 seconds               0.0.0.0:80-&gt;80/tcp   myNginxServer
a614c7d47659        nginx               &quot;/docker-entrypoint.…&quot;   31 minutes ago      Exited (0) 12 minutes ago                        laughing_newton
7a1e826a9a25        nginx               &quot;/docker-entrypoint.…&quot;   About an hour ago   Exited (0) 42 minutes ago                        stoic_sutherland
</pre>

### Running nginx container of specific version
Command to run 1.17 version of nginx `docker container run --publish 80:80 --detach --name myNginxServer2 nginx:1.17
`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run --publish 80:80 --detach --name myNginxServer2 nginx:1.17
Unable to find image &apos;nginx:1.17&apos; locally
1.17: Pulling from library/nginx
afb6ec6fdc1c: Pull complete 
b90c53a0b692: Pull complete 
11fa52a0fdc0: Pull complete 
Digest: sha256:6fff55753e3b34e36e24e37039ee9eae1fe38a6420d8ae16ef37c92d1eb26699
Status: Downloaded newer image for nginx:1.17
124a0562fbb59f4c17ccad132b00de289a3eff8b2adf88ac53a40ce552f6de1c
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                NAMES
124a0562fbb5        nginx:1.17          &quot;nginx -g &apos;daemon of…&quot;   14 seconds ago      Up 13 seconds       0.0.0.0:80-&gt;80/tcp   myNginxServer2
</pre>

### Getting logs of a container
Now we are running the container as a background process . If we need to get the logs of the container then we need to us e `docker container logs {containerName}` command
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container logs myNginxServer2
172.17.0.1 - - [23/Jun/2020:08:45:07 +0000] &quot;GET / HTTP/1.1&quot; 200 612 &quot;-&quot; &quot;Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:77.0) Gecko/20100101 Firefox/77.0&quot; &quot;-&quot;
172.17.0.1 - - [23/Jun/2020:08:45:08 +0000] &quot;GET / HTTP/1.1&quot; 304 0 &quot;-&quot; &quot;Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:77.0) Gecko/20100101 Firefox/77.0&quot; &quot;-&quot;
172.17.0.1 - - [23/Jun/2020:08:45:08 +0000] &quot;GET / HTTP/1.1&quot; 304 0 &quot;-&quot; &quot;Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:77.0) Gecko/20100101 Firefox/77.0&quot; &quot;-&quot;
172.17.0.1 - - [23/Jun/2020:08:45:08 +0000] &quot;GET / HTTP/1.1&quot; 304 0 &quot;-&quot; &quot;Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:77.0) Gecko/20100101 Firefox/77.0&quot; &quot;-&quot;
172.17.0.1 - - [23/Jun/2020:08:45:09 +0000] &quot;GET / HTTP/1.1&quot; 304 0 &quot;-&quot; &quot;Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:77.0) Gecko/20100101 Firefox/77.0&quot; &quot;-&quot;
172.17.0.1 - - [23/Jun/2020:08:45:09 +0000] &quot;GET / HTTP/1.1&quot; 304 0 &quot;-&quot; &quot;Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:77.0) Gecko/20100101 Firefox/77.0&quot; &quot;-&quot;
172.17.0.1 - - [23/Jun/2020:08:45:09 +0000] &quot;GET / HTTP/1.1&quot; 304 0 &quot;-&quot; &quot;Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:77.0) Gecko/20100101 Firefox/77.0&quot; &quot;-&quot;
</pre>

### Get the processes running inside a container
`docker container top {containerName}` command is used to get the process level details inside a container

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container top myNginxServer2
UID                 PID                 PPID                C                   STIME               TTY                 TIME                CMD
root                7329                7313                0                   13:19               ?                   00:00:00            nginx: master process nginx -g daemon off;
systemd+            7371                7329                0                   13:19               ?                   00:00:00            nginx: worker process
</pre>

### Stop a container
To stop a container we need to use `docker container stop {containerId}` command
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                NAMES
124a0562fbb5        nginx:1.17          &quot;nginx -g &apos;daemon of…&quot;   About an hour ago   Up About an hour    0.0.0.0:80-&gt;80/tcp   myNginxServer2
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container stop 124
124
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                         PORTS               NAMES
124a0562fbb5        nginx:1.17          &quot;nginx -g &apos;daemon of…&quot;   About an hour ago   Exited (0) 16 seconds ago                          myNginxServer2
5e7ca2dd2717        nginx               &quot;/docker-entrypoint.…&quot;   2 hours ago         Exited (0) About an hour ago                       myNginxServer
a614c7d47659        nginx               &quot;/docker-entrypoint.…&quot;   2 hours ago         Exited (0) 2 hours ago                             laughing_newton
7a1e826a9a25        nginx               &quot;/docker-entrypoint.…&quot;   3 hours ago         Exited (0) 2 hours ago                             stoic_sutherland
</pre>


### Remove container
To remove a container use `docker container rm {containerId}`.
`docker container rm {containerId}` will not be able to remove running container. In order to remove running container use -f flag `docker container rm -f {containerId}`

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                         PORTS               NAMES
124a0562fbb5        nginx:1.17          &quot;nginx -g &apos;daemon of…&quot;   About an hour ago   Exited (0) 16 seconds ago                          myNginxServer2
5e7ca2dd2717        nginx               &quot;/docker-entrypoint.…&quot;   2 hours ago         Exited (0) About an hour ago                       myNginxServer
a614c7d47659        nginx               &quot;/docker-entrypoint.…&quot;   2 hours ago         Exited (0) 2 hours ago                             laughing_newton
7a1e826a9a25        nginx               &quot;/docker-entrypoint.…&quot;   3 hours ago         Exited (0) 2 hours ago                             stoic_sutherland
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container rm -f 124
124
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                         PORTS               NAMES
5e7ca2dd2717        nginx               &quot;/docker-entrypoint.…&quot;   2 hours ago         Exited (0) About an hour ago                       myNginxServer
a614c7d47659        nginx               &quot;/docker-entrypoint.…&quot;   2 hours ago         Exited (0) 2 hours ago                             laughing_newton
7a1e826a9a25        nginx               &quot;/docker-entrypoint.…&quot;   3 hours ago         Exited (0) 2 hours ago                             stoic_sutherland
</pre>

### Shorthand of detach(d) and publish(p) can be also used
exp: `docker container run -p 80:80 -d --name mynginx nginx
`