### Persistent data
As we no containers are immutable. The data created by the container is lost once the container is removed. For instance we are creating a file inside an alpine container

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile/nodeApp</b></font>$ docker container run -it alpine sh
Unable to find image &apos;alpine:latest&apos; locally
latest: Pulling from library/alpine
df20fa9351a1: Pull complete 
Digest: sha256:185518070891758909c9f839cf4ca393ee977ac378609f700f60a771a2dfe321
Status: Downloaded newer image for alpine:latest
/ # pwd
/
/ # ls
<font color="#3465A4"><b>bin</b></font>    <font color="#3465A4"><b>dev</b></font>    <font color="#3465A4"><b>etc</b></font>    <font color="#3465A4"><b>home</b></font>   <font color="#3465A4"><b>lib</b></font>    <font color="#3465A4"><b>media</b></font>  <font color="#3465A4"><b>mnt</b></font>    <font color="#3465A4"><b>opt</b></font>    <font color="#3465A4"><b>proc</b></font>   <font color="#3465A4"><b>root</b></font>   <font color="#3465A4"><b>run</b></font>    <font color="#3465A4"><b>sbin</b></font>   <font color="#3465A4"><b>srv</b></font>    <font color="#3465A4"><b>sys</b></font>    <font color="#3465A4"><b>tmp</b></font>    <font color="#3465A4"><b>usr</b></font>    <font color="#3465A4"><b>var</b></font>
/ # cd usr
/usr # ls
<font color="#3465A4"><b>bin</b></font>    <font color="#3465A4"><b>lib</b></font>    <font color="#3465A4"><b>local</b></font>  <font color="#3465A4"><b>sbin</b></font>   <font color="#3465A4"><b>share</b></font>
/usr # cd share 
/usr/share # ls
<font color="#3465A4"><b>apk</b></font>     <font color="#3465A4"><b>man</b></font>     <font color="#3465A4"><b>misc</b></font>    <font color="#3465A4"><b>udhcpc</b></font>
/usr/share # mkdir temp
/usr/share # cd temp
/usr/share/temp # echo &quot;Hello This text file is being created from alpine container&quot; &gt; t1.txt
/usr/share/temp # ls
t1.txt
/usr/share/temp # cat t1.txt 
Hello This text file is being created from alpine container
/usr/share/temp # 
</pre>
Once we remove the container we won't be able to retrieve the file. 

### How to deal persistent data 
There are two ways to deal this 
* **Volumes**
* **Bind Mounting**

### Volumes
Let's look into docker file of my sql
![](https://github.com/kumar159man/DockerConcepts/blob/master/mysqlDockerFile.PNG)

You can see the VOLUME in docker file it means that mysql container will put data in the location specified. If we remove the container then also this volume will be available in the host

Let's pull mysql image and inspect the image
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker image inspect -f &apos;{{.ContainerConfig.Volumes}}&apos; mysql
map[/var/lib/mysql:{}]
</pre>

Volume has been mapped to /var/lib/mysql in the image.

### Run mysql container
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run -d -e MYSQL_ALLOW_EMPTY_PASSWORD=yes --name mysql1 mysql
0075c93d357ee94fa844595cefbee1cb79da3271b245900531cf6844df129694
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                 NAMES
0075c93d357e        mysql               &quot;docker-entrypoint.s…&quot;   8 seconds ago       Up 8 seconds        3306/tcp, 33060/tcp   mysql1
</pre>

Now inspect this container
<pre>&quot;Mounts&quot;: [
            {
                &quot;Type&quot;: &quot;volume&quot;,
                &quot;Name&quot;: &quot;88a22fcf98339b27b2cb33e0b40d03592df64d9a0b9ccbebf2df4b5b5072e939&quot;,
                &quot;Source&quot;: &quot;/var/lib/docker/volumes/88a22fcf98339b27b2cb33e0b40d03592df64d9a0b9ccbebf2df4b5b5072e939/_data&quot;,
                &quot;Destination&quot;: &quot;/var/lib/mysql&quot;,
                &quot;Driver&quot;: &quot;local&quot;,/va
                &quot;Mode&quot;: &quot;&quot;,
                &quot;RW&quot;: true,
                &quot;Propagation&quot;: &quot;&quot;
            }
        ],
</pre>
* Mount shows all the details of the volume
 
Let's list the volumes
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker volume ls
DRIVER              VOLUME NAME
local               88a22fcf98339b27b2cb33e0b40d03592df64d9a0b9ccbebf2df4b5b5072e939
</pre>
 
Let's start another instance of mysql and again list the volume

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run -d -e MYSQL_ALLOW_EMPTY_PASSWORD=yes --name mysql2 mysql
a89f2685601e58fa6797608afda4915bae6a8950c35b003e59565856991954bb
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                 NAMES
a89f2685601e        mysql               &quot;docker-entrypoint.s…&quot;   8 seconds ago       Up 7 seconds        3306/tcp, 33060/tcp   mysql2
0075c93d357e        mysql               &quot;docker-entrypoint.s…&quot;   12 minutes ago      Up 12 minutes       3306/tcp, 33060/tcp   mysql1
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker volume ls
DRIVER              VOLUME NAME
local               4b3069a6af879339f829de762f0903f3d0cef3d7482def39987660b25ceff96a
local               88a22fcf98339b27b2cb33e0b40d03592df64d9a0b9ccbebf2df4b5b5072e939
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ 
</pre>

Another volume has been created. Let's inspect the volume
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker volume inspect 4b3069a6af879339f829de762f0903f3d0cef3d7482def39987660b25ceff96a
[
    {
        &quot;CreatedAt&quot;: &quot;2020-06-29T12:08:51+05:30&quot;,
        &quot;Driver&quot;: &quot;local&quot;,
        &quot;Labels&quot;: null,
        &quot;Mountpoint&quot;: &quot;/var/lib/docker/volumes/4b3069a6af879339f829de762f0903f3d0cef3d7482def39987660b25ceff96a/_data&quot;,
        &quot;Name&quot;: &quot;4b3069a6af879339f829de762f0903f3d0cef3d7482def39987660b25ceff96a&quot;,
        &quot;Options&quot;: null,
        &quot;Scope&quot;: &quot;local&quot;
    }
]
</pre>

Here also we don't get any info about the container whose volume is this

How to resolve this issue use **named volume** while running the container

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run -d -e MYSQL_ALLOW_EMPTY_PASSWORD=yes --name mysql2 -v mysqldb:/var/lib/mysql mysql
ebadc96e9e8b6d4562a831e0b2d2742f16cd95a0c06ec57ee70a8d31515fbfc0
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker volume ls
DRIVER              VOLUME NAME
local               mysqldb
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker volume inspect mysqldb 
[
    {
        &quot;CreatedAt&quot;: &quot;2020-06-29T12:19:20+05:30&quot;,
        &quot;Driver&quot;: &quot;local&quot;,
        &quot;Labels&quot;: null,
        &quot;Mountpoint&quot;: &quot;/var/lib/docker/volumes/mysqldb/_data&quot;,
        &quot;Name&quot;: &quot;mysqldb&quot;,
        &quot;Options&quot;: null,
        &quot;Scope&quot;: &quot;local&quot;
    }
]
</pre>

Let's remove the container and spin a new one and attach the same volume
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run -d -e MYSQL_ALLOW_EMPTY_PASSWORD=yes --name mysql1 -v mysqldb:/var/lib/mysql mysql
cc47eeb0608ce5c3e182ab2bb2d7860f448f21ae2f5fedbc31978f98bd05a3b6
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container inspect cc
</pre>
<pre>&quot;Mounts&quot;: [
            {
                &quot;Type&quot;: &quot;volume&quot;,
                &quot;Name&quot;: &quot;mysqldb&quot;,
                &quot;Source&quot;: &quot;/var/lib/docker/volumes/mysqldb/_data&quot;,
                &quot;Destination&quot;: &quot;/var/lib/mysql&quot;,
                &quot;Driver&quot;: &quot;local&quot;,
                &quot;Mode&quot;: &quot;z&quot;,
                &quot;RW&quot;: true,
                &quot;Propagation&quot;: &quot;&quot;
            }
</pre>

### Bind mounting
Another way to handle persistent data is to use bind mounting. In bind mounting we are telling container to share the host space to handle persistent data.
It is same as -v flag 
command to do that `docker container run -d -p 80:80 -v {host path}:{container path} nginx`

Let us try out an example . Spin up a nginx container and bind a host path with /usr/share/nginx/html directory of the container
once the container spins we will see all the files present on the host directory on the container
Contents on host directory
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile/dockerfileforCustomNginx</b></font>$ ls
Dockerfile  index.html  t1.txt
</pre>

**Start the container with bind mounting**
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile/dockerfileforCustomNginx</b></font>$ docker container run -d -p 80:80 -v /home/myubuntu/Desktop/docKerFile/dockerfileforCustomNginx:/usr/share/nginx/html/ nginx
555174f01cdf975da53fa9e708e66f229907eff3a356fb774b17fe0f521a19a2
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile/dockerfileforCustomNginx</b></font>$ docker container exec -it 555 bash
root@555174f01cdf:/# cd /usr/share/nginx/html/
root@555174f01cdf:/usr/share/nginx/html# ls
Dockerfile  index.html	t1.txt
</pre>

 