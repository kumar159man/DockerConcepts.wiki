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

### Docker Image Layers
![](https://github.com/kumar159man/DockerConcepts/blob/master/Docker%20Image%20layers.jpg)

Docker image file system is Union file system. Every layer has it's unique sha encrypted #.

### How to get history of image layers
Through history command we can have the details of different layer in an image . Command `docker image history {imageName:Tag}`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker image history nginx:latest
IMAGE               CREATED             CREATED BY                                      SIZE                COMMENT
2622e6cca7eb        2 weeks ago         /bin/sh -c #(nop)  CMD [&quot;nginx&quot; &quot;-g&quot; &quot;daemon…   0B                  
&lt;missing&gt;           2 weeks ago         /bin/sh -c #(nop)  STOPSIGNAL SIGTERM           0B                  
&lt;missing&gt;           2 weeks ago         /bin/sh -c #(nop)  EXPOSE 80                    0B                  
&lt;missing&gt;           2 weeks ago         /bin/sh -c #(nop)  ENTRYPOINT [&quot;/docker-entr…   0B                  
&lt;missing&gt;           2 weeks ago         /bin/sh -c #(nop) COPY file:cc7d4f1d03426ebd…   1.04kB              
&lt;missing&gt;           2 weeks ago         /bin/sh -c #(nop) COPY file:b96f664d94ca7bbe…   1.96kB              
&lt;missing&gt;           2 weeks ago         /bin/sh -c #(nop) COPY file:d68fadb480cbc781…   1.09kB              
&lt;missing&gt;           2 weeks ago         /bin/sh -c set -x     &amp;&amp; addgroup --system -…   62.9MB              
&lt;missing&gt;           2 weeks ago         /bin/sh -c #(nop)  ENV PKG_RELEASE=1~buster     0B                  
&lt;missing&gt;           2 weeks ago         /bin/sh -c #(nop)  ENV NJS_VERSION=0.4.1        0B                  
&lt;missing&gt;           2 weeks ago         /bin/sh -c #(nop)  ENV NGINX_VERSION=1.19.0     0B                  
&lt;missing&gt;           2 weeks ago         /bin/sh -c #(nop)  LABEL maintainer=NGINX Do…   0B                  
&lt;missing&gt;           2 weeks ago         /bin/sh -c #(nop)  CMD [&quot;bash&quot;]                 0B                  
&lt;missing&gt;           2 weeks ago         /bin/sh -c #(nop) ADD file:4d35f6c8bbbe6801c…   69.2MB              
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ 
</pre>

### How to get metadata of an image
Use inspect command to get the meta data. Command `docker image inspect {imageName}`
<pre>docker image inspect nginx
[
    {
        &quot;Id&quot;: &quot;sha256:2622e6cca7ebbb6e310743abce3fc47335393e79171b9d76ba9d4f446ce7b163&quot;,
        &quot;RepoTags&quot;: [
            &quot;nginx:latest&quot;
        ],
        &quot;RepoDigests&quot;: [
            &quot;nginx@sha256:21f32f6c08406306d822a0e6e8b7dc81f53f336570e852e25fbe1e3e3d0d0133&quot;
        ],
        &quot;Parent&quot;: &quot;&quot;,
        &quot;Comment&quot;: &quot;&quot;,
        &quot;Created&quot;: &quot;2020-06-09T16:57:42.632836191Z&quot;,
        &quot;Container&quot;: &quot;53e54c20f21e263548ac09475373e20dfef58dd38aebc6caec258b4ff6c2446c&quot;,
        &quot;ContainerConfig&quot;: {
            &quot;Hostname&quot;: &quot;53e54c20f21e&quot;,
            &quot;Domainname&quot;: &quot;&quot;,
            &quot;User&quot;: &quot;&quot;,
            &quot;AttachStdin&quot;: false,
            &quot;AttachStdout&quot;: false,
            &quot;AttachStderr&quot;: false,
            &quot;ExposedPorts&quot;: {
                &quot;80/tcp&quot;: {}
            },
            &quot;Tty&quot;: false,
            &quot;OpenStdin&quot;: false,
            &quot;StdinOnce&quot;: false,
            &quot;Env&quot;: [
                &quot;PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin&quot;,
                &quot;NGINX_VERSION=1.19.0&quot;,
                &quot;NJS_VERSION=0.4.1&quot;,
                &quot;PKG_RELEASE=1~buster&quot;
            ],
            &quot;Cmd&quot;: [
                &quot;/bin/sh&quot;,
                &quot;-c&quot;,
                &quot;#(nop) &quot;,
                &quot;CMD [\&quot;nginx\&quot; \&quot;-g\&quot; \&quot;daemon off;\&quot;]&quot;
            ],
            &quot;ArgsEscaped&quot;: true,
            &quot;Image&quot;: &quot;sha256:096f75b5300eeb60b7ec16dcf3bcd48abcde14a9a379a96f42d5ffc26fcfdf1b&quot;,
            &quot;Volumes&quot;: null,
            &quot;WorkingDir&quot;: &quot;&quot;,
            &quot;Entrypoint&quot;: [
                &quot;/docker-entrypoint.sh&quot;
            ],
            &quot;OnBuild&quot;: null,
            &quot;Labels&quot;: {
                &quot;maintainer&quot;: &quot;NGINX Docker Maintainers &lt;docker-maint@nginx.com&gt;&quot;
            },
            &quot;StopSignal&quot;: &quot;SIGTERM&quot;
        },
        &quot;DockerVersion&quot;: &quot;18.09.7&quot;,
        &quot;Author&quot;: &quot;&quot;,
        &quot;Config&quot;: {
            &quot;Hostname&quot;: &quot;&quot;,
            &quot;Domainname&quot;: &quot;&quot;,
            &quot;User&quot;: &quot;&quot;,
            &quot;AttachStdin&quot;: false,
            &quot;AttachStdout&quot;: false,
            &quot;AttachStderr&quot;: false,
            &quot;ExposedPorts&quot;: {
                &quot;80/tcp&quot;: {}
            },
            &quot;Tty&quot;: false,
            &quot;OpenStdin&quot;: false,
            &quot;StdinOnce&quot;: false,
            &quot;Env&quot;: [
                &quot;PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin&quot;,
                &quot;NGINX_VERSION=1.19.0&quot;,
                &quot;NJS_VERSION=0.4.1&quot;,
                &quot;PKG_RELEASE=1~buster&quot;
            ],
            &quot;Cmd&quot;: [
                &quot;nginx&quot;,
                &quot;-g&quot;,
                &quot;daemon off;&quot;
            ],
            &quot;ArgsEscaped&quot;: true,
            &quot;Image&quot;: &quot;sha256:096f75b5300eeb60b7ec16dcf3bcd48abcde14a9a379a96f42d5ffc26fcfdf1b&quot;,
            &quot;Volumes&quot;: null,
            &quot;WorkingDir&quot;: &quot;&quot;,
            &quot;Entrypoint&quot;: [
                &quot;/docker-entrypoint.sh&quot;
            ],
            &quot;OnBuild&quot;: null,
            &quot;Labels&quot;: {
                &quot;maintainer&quot;: &quot;NGINX Docker Maintainers &lt;docker-maint@nginx.com&gt;&quot;
            },
            &quot;StopSignal&quot;: &quot;SIGTERM&quot;
        },
        &quot;Architecture&quot;: &quot;amd64&quot;,
        &quot;Os&quot;: &quot;linux&quot;,
        &quot;Size&quot;: 132122017,
        &quot;VirtualSize&quot;: 132122017,
        &quot;GraphDriver&quot;: {
            &quot;Data&quot;: {
                &quot;LowerDir&quot;: &quot;/var/lib/docker/overlay2/23136e22714301b6ef187df970a65a795ac1fb1e9d361b59b98acd371b7b144c/diff:/var/lib/docker/overlay2/36a4ff3967798a90044811ebafe50b317087f600c9577655b86c88b806cbdb78/diff:/var/lib/docker/overlay2/0cf55471fe0b19c1fd8bbbcaa368178b60b2716302774ce0a1c46fb6c0b5e1de/diff:/var/lib/docker/overlay2/47e48849f502fdb398f8a6449184496a5d4e7a1ed24fb06da90bdaea4b2515c2/diff&quot;,
                &quot;MergedDir&quot;: &quot;/var/lib/docker/overlay2/0a755893284a121ffe6175b6c32fa294265e398a62de3c6972df440b7e29f0f9/merged&quot;,
                &quot;UpperDir&quot;: &quot;/var/lib/docker/overlay2/0a755893284a121ffe6175b6c32fa294265e398a62de3c6972df440b7e29f0f9/diff&quot;,
                &quot;WorkDir&quot;: &quot;/var/lib/docker/overlay2/0a755893284a121ffe6175b6c32fa294265e398a62de3c6972df440b7e29f0f9/work&quot;
            },
            &quot;Name&quot;: &quot;overlay2&quot;
        },
        &quot;RootFS&quot;: {
            &quot;Type&quot;: &quot;layers&quot;,
            &quot;Layers&quot;: [
                &quot;sha256:13cb14c2acd34e45446a50af25cb05095a17624678dbafbcc9e26086547c1d74&quot;,
                &quot;sha256:d4cf327d8ef50eb2e31b646f17217a3baf455391bfd59bce47df50c770ff8c07&quot;,
                &quot;sha256:7c7d7f4461826dd22f9234a81f9bed9c0bdb0b70b3ce66228bfc87418a9b8313&quot;,
                &quot;sha256:9040af41bb6677b114134de15ddeb10b070eb1f940dbbe277574ee154d89f6b9&quot;,
                &quot;sha256:f978b9ed3f26a49b55cf4849e4cadb29335be45a633cbe95a2f4e445e70086bf&quot;
            ]
        },
        &quot;Metadata&quot;: {
            &quot;LastTagTime&quot;: &quot;0001-01-01T00:00:00Z&quot;
        }
    }
]
</pre>


### Image tags
Let's talk about tags of an image. Let's go to docker hub and search for nginx and look into tag section
![](https://github.com/kumar159man/DockerConcepts/blob/master/nginxTags.PNG)

Let's pull images with tags 1.19.0, mainline and latest
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker pull nginx:1.19.0
1.19.0: Pulling from library/nginx
8559a31e96f4: Pull complete 
8d69e59170f7: Pull complete 
3f9f1ec1d262: Pull complete 
d1f5ff4f210d: Pull complete 
1e22bfa8652e: Pull complete 
Digest: sha256:21f32f6c08406306d822a0e6e8b7dc81f53f336570e852e25fbe1e3e3d0d0133
Status: Downloaded newer image for nginx:1.19.0
docker.io/library/nginx:1.19.0
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker pull nginx:mainline
mainline: Pulling from library/nginx
Digest: sha256:21f32f6c08406306d822a0e6e8b7dc81f53f336570e852e25fbe1e3e3d0d0133
Status: Downloaded newer image for nginx:mainline
docker.io/library/nginx:mainline
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker pull nginx:latest
latest: Pulling from library/nginx
Digest: sha256:21f32f6c08406306d822a0e6e8b7dc81f53f336570e852e25fbe1e3e3d0d0133
Status: Downloaded newer image for nginx:latest
docker.io/library/nginx:latest
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ 
</pre>

**Observation**
* When command `docker pull nginx:1.19.0` was fired then the docker engine was looking for the image in local it didn't find it and downloaded the image form docker hub. For the image sha256:21f32f6c08406306d822a0e6e8b7dc81f53f336570e852e25fbe1e3e3d0d0133  was generated
* When we try to pull  nginx:mainline and  nginx:latest same sha value could be seen
* This means a single image can be given multiple tags 

Lets list these images. Image Id is same for all the tags.
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker image ls
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
nginx               1.19.0              2622e6cca7eb        2 weeks ago         132MB
nginx               latest              2622e6cca7eb        2 weeks ago         132MB
nginx               mainline            2622e6cca7eb        2 weeks ago         132MB
</pre>

### Image tagging
Let's re tag the nginx latest image by using 
`docker image tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker image ls
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
nginx               1.19.0              2622e6cca7eb        2 weeks ago         132MB
nginx               latest              2622e6cca7eb        2 weeks ago         132MB
nginx               mainline            2622e6cca7eb        2 weeks ago         132MB
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker image tag nginx:latest makumar159/mydockeimg_1234
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker image ls
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
nginx               1.19.0              2622e6cca7eb        2 weeks ago         132MB
nginx               latest              2622e6cca7eb        2 weeks ago         132MB
nginx               mainline            2622e6cca7eb        2 weeks ago         132MB
makumar159/mydockeimg_1234   latest              2622e6cca7eb        2 weeks ago         132MB
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ 
</pre>

A new Repository has been created makumar159/mydockeimg_1234 with tag latest

### Push this image to docker hub
You should have an account on docker hub before pushing the image to docker hub and a repo

use `docker login` for pushing the image to docker hub. It stores the credential in profile. After pushing the image run command `docker logout` to flush the credentials.
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker login
Login with your Docker ID to push and pull images from Docker Hub. If you don&apos;t have a Docker ID, head over to https://hub.docker.com to create one.
Username: makumar159
Password: 
WARNING! Your password will be stored unencrypted in /home/myubuntu/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store
</pre>

Now use `docker push` to push the image to docker hub
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker push makumar159/mydockeimg_1234
The push refers to repository [docker.io/makumar159/mydockeimg_1234]
f978b9ed3f26: Pushed 
9040af41bb66: Pushed 
7c7d7f446182: Pushed 
d4cf327d8ef5: Pushed 
13cb14c2acd3: Pushed 
latest: digest: sha256:0efad4d09a419dc6d574c3c3baacb804a530acd61d5eba72cb1f14e1f5ac0c8f size: 1362
</pre>

In docker hub image can be seen
![](https://github.com/kumar159man/DockerConcepts/blob/master/dockerPush1.PNG)

Now let's retag and push again
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker image tag makumar159/mydockeimg_1234:latest makumar159/mydockeimg_1234:1.0.01
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker image ls
REPOSITORY                   TAG                 IMAGE ID            CREATED             SIZE
nginx                        1.19.0              2622e6cca7eb        2 weeks ago         132MB
nginx                        latest              2622e6cca7eb        2 weeks ago         132MB
nginx                        mainline            2622e6cca7eb        2 weeks ago         132MB
makumar159/mydockeimg_1234   1.0.01              2622e6cca7eb        2 weeks ago         132MB
makumar159/mydockeimg_1234   latest              2622e6cca7eb        2 weeks ago         132MB
</pre>


<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker push makumar159/mydockeimg_1234:1.0.01
The push refers to repository [docker.io/makumar159/mydockeimg_1234]
f978b9ed3f26: Layer already exists 
9040af41bb66: Layer already exists 
7c7d7f446182: Layer already exists 
d4cf327d8ef5: Layer already exists 
13cb14c2acd3: Layer already exists 
1.0.01: digest: sha256:0efad4d09a419dc6d574c3c3baacb804a530acd61d5eba72cb1f14e1f5ac0c8f size: 1362
</pre>

Like download image will check for difference in layers and push the change accordingly
In docker hub we can see this tag 
![](https://github.com/kumar159man/DockerConcepts/blob/master/dockerPush2.PNG)






 
