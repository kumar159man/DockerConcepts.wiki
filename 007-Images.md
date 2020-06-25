# Images

Fundamentally, a container is nothing but a running process, with some added encapsulation features applied to it in order to keep it isolated from the host and from other containers. One of the most important aspects of container isolation is that each container interacts with its own private filesystem; this filesystem is provided by a Docker image. An image includes everything needed to run an application - the code or binary, runtimes, dependencies, and any other filesystem objects required.

Lets drill down more into images

### Where to find images
Docker images can be found on docker hub. docker hub is an official repository for docker images. 

### What happens when you run a container on a host
Container can be started on a host by using `docker container run -itd {imageName}` if the image is available on the host then container will start on host using the image stored on the host. If image is not present on the host then the image gets downloaded from docker hub

### How to list images on host
`docker image ls ` is the command to get the images on the host
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker image ls
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
centos              latest              831691599b88        8 days ago          215MB
nginx               latest              2622e6cca7eb        2 weeks ago         132MB
alpine              latest              a24bb4013296        3 weeks ago         5.57MB
centos              7                   b5b4d78bc90c        7 weeks ago         203MB
elasticsearch       2                   5e9d896dc62c        21 months ago       479MB
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ 

</pre>

* REPOSITORY: Image name
* Tag: tag a specific image, and multiple tags (image instances) can be associated with a single name, the name is really a repository for all tagged images of the same name. For example consider an image called fedora. It may be tagged with 18, 19, or 20, etc. to manage different versions.
* IMAGE ID :Every image has it's id
* CREATED : When image was created
* SIZE : Size of the image


### Download image to host
For downloading the image to host machine pull command is used. Lets download alpine version of nginx
`docker pull {image:Tag} `. Below we have downloaded nginx alpine version
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker pull nginx:1.19.0-alpine
1.19.0-alpine: Pulling from library/nginx
cbdbe7a5bc2a: Pull complete 
10c113fb0c77: Pull complete 
9ba64393807b: Pull complete 
262f9908119d: Pull complete 
c4a057508f96: Pull complete 
Digest: sha256:17ba9c1ca3dbea0b44f7c890862161c4976f66ebb33e8fdd4452417aebba8e64
Status: Downloaded newer image for nginx:1.19.0-alpine
docker.io/library/nginx:1.19.0-alpine
</pre>


