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




