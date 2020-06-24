# Docker Networking
### Default Docker network
![](https://github.com/kumar159man/DockerConcepts/blob/master/docker%20Networking.PNG)

### What happens when we use -p
-p flags forward all the traffic from host port to container.
### How to see the container port
`docker container ls`
also gives you the port details and command `docker container port {containerName}` will also gives you the details of the port of a specific container
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                NAMES
e8b3a17b8007        nginx               &quot;/docker-entrypoint.…&quot;   16 hours ago        Up 13 hours         0.0.0.0:80-&gt;80/tcp   MyNginx2
b713fbf7b6d2        nginx               &quot;/docker-entrypoint.…&quot;   16 hours ago        Up 13 hours         0.0.0.0:81-&gt;80/tcp   MyNginx1
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container port MyNginx1
80/tcp -&gt; 0.0.0.0:81
</pre>

### Default Docker Network drivers
`docker network ls` will return you the network available on the host
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker network ls
NETWORK ID          NAME                DRIVER              SCOPE
f8a99ba4036f        bridge              bridge              local
bec1eef57b3e        host                host                local
089bdeef8327        none                null                local
</pre>

`docker network inspect {networkName}` will return you the details of the specific network

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker network inspect bridge
[
    {
        &quot;Name&quot;: &quot;bridge&quot;,
        &quot;Id&quot;: &quot;f8a99ba4036f12b7347e6b7792f04b4f4e95d26b967f50204cc55566d7bc8301&quot;,
        &quot;Created&quot;: &quot;2020-06-22T23:23:49.476587516+05:30&quot;,
        &quot;Scope&quot;: &quot;local&quot;,
        &quot;Driver&quot;: &quot;bridge&quot;,
        &quot;EnableIPv6&quot;: false,
        &quot;IPAM&quot;: {
            &quot;Driver&quot;: &quot;default&quot;,
            &quot;Options&quot;: null,
            &quot;Config&quot;: [
                {
                    &quot;Subnet&quot;: &quot;172.17.0.0/16&quot;,
                    &quot;Gateway&quot;: &quot;172.17.0.1&quot;
                }
            ]
        },
        &quot;Internal&quot;: false,
        &quot;Attachable&quot;: false,
        &quot;Ingress&quot;: false,
        &quot;ConfigFrom&quot;: {
            &quot;Network&quot;: &quot;&quot;
        },
        &quot;ConfigOnly&quot;: false,
        &quot;Containers&quot;: {
            &quot;b713fbf7b6d2a4fca88534230e2e942f76d6477b5d4cafea09e044e62730a7d1&quot;: {
                &quot;Name&quot;: &quot;MyNginx1&quot;,
                &quot;EndpointID&quot;: &quot;496b831c3cf46c67f603343599f1cca5c33caaec3e34dcb75aeab5eecdfaf9ad&quot;,
                &quot;MacAddress&quot;: &quot;02:42:ac:11:00:03&quot;,
                &quot;IPv4Address&quot;: &quot;172.17.0.3/16&quot;,
                &quot;IPv6Address&quot;: &quot;&quot;
            },
            &quot;e8b3a17b8007f9c6a3d2e873b85cb6bd5441072b4112036d0dd8ecde0b19409b&quot;: {
                &quot;Name&quot;: &quot;MyNginx2&quot;,
                &quot;EndpointID&quot;: &quot;98566a7e5a4db106e25ca96ac1caa36ac37fec7781017208f976bfaeaa2eb3a9&quot;,
                &quot;MacAddress&quot;: &quot;02:42:ac:11:00:02&quot;,
                &quot;IPv4Address&quot;: &quot;172.17.0.2/16&quot;,
                &quot;IPv6Address&quot;: &quot;&quot;
            }
        },
        &quot;Options&quot;: {
            &quot;com.docker.network.bridge.default_bridge&quot;: &quot;true&quot;,
            &quot;com.docker.network.bridge.enable_icc&quot;: &quot;true&quot;,
            &quot;com.docker.network.bridge.enable_ip_masquerade&quot;: &quot;true&quot;,
            &quot;com.docker.network.bridge.host_binding_ipv4&quot;: &quot;0.0.0.0&quot;,
            &quot;com.docker.network.bridge.name&quot;: &quot;docker0&quot;,
            &quot;com.docker.network.driver.mtu&quot;: &quot;1500&quot;
        },
        &quot;Labels&quot;: {}
    }
</pre>
In above JSON response details of bridge network is given


### What is bridge, host and none network
**bridge:** The default network driver. If you don’t specify a driver, this is the type of network you are creating. Bridge networks are usually used when your applications run in standalone containers that need to communicate.

**host:** For standalone containers, remove network isolation between the container and the Docker host, and use the host’s networking directly. host is only available for swarm services on Docker 17.06 and higher.

**none:** For this container, disable all networking. Usually used in conjunction with a custom network driver. none is not available for swarm services

### Running containers on default bridge network
If you don't specify the network while running a container then it runs on bridge network.As it is the default network.

Let's start two alpine containers
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run -dit --name Alpine1 alpine ash
Unable to find image &apos;alpine:latest&apos; locally
latest: Pulling from library/alpine
df20fa9351a1: Pull complete 
Digest: sha256:185518070891758909c9f839cf4ca393ee977ac378609f700f60a771a2dfe321
Status: Downloaded newer image for alpine:latest
712ee3e93f092a913c9adaad736693759c68854a7fd3f1ab041702049096a612
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run -dit --name Alpine2 alpine ash
0b67e65069977148573359ae219e9cfa0cfc494e1bc825ac2d84814950e3d5b2
</pre>

Let's check whether these containers are running or not
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls
CONTAINER ID        IMAGE               COMMAND             CREATED              STATUS              PORTS               NAMES
0b67e6506997        alpine              &quot;ash&quot;               About a minute ago   Up About a minute                       Alpine2
712ee3e93f09        alpine              &quot;ash&quot;               About a minute ago   Up About a minute                       Alpine1
</pre>

Now Let's inspect bridge network 
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker network inspect bridge
[
    {
        &quot;Name&quot;: &quot;bridge&quot;,
        &quot;Id&quot;: &quot;f8a99ba4036f12b7347e6b7792f04b4f4e95d26b967f50204cc55566d7bc8301&quot;,
        &quot;Created&quot;: &quot;2020-06-22T23:23:49.476587516+05:30&quot;,
        &quot;Scope&quot;: &quot;local&quot;,
        &quot;Driver&quot;: &quot;bridge&quot;,
        &quot;EnableIPv6&quot;: false,
        &quot;IPAM&quot;: {
            &quot;Driver&quot;: &quot;default&quot;,
            &quot;Options&quot;: null,
            &quot;Config&quot;: [
                {
                    &quot;Subnet&quot;: &quot;172.17.0.0/16&quot;,
                    &quot;Gateway&quot;: &quot;172.17.0.1&quot;
                }
            ]
        },
        &quot;Internal&quot;: false,
        &quot;Attachable&quot;: false,
        &quot;Ingress&quot;: false,
        &quot;ConfigFrom&quot;: {
            &quot;Network&quot;: &quot;&quot;
        },
        &quot;ConfigOnly&quot;: false,
        &quot;Containers&quot;: {
            &quot;0b67e65069977148573359ae219e9cfa0cfc494e1bc825ac2d84814950e3d5b2&quot;: {
                &quot;Name&quot;: &quot;Alpine2&quot;,
                &quot;EndpointID&quot;: &quot;39ae150e5c39fc4dd28442cb17792236a4aa9207e76edec103e16a9c61e069fd&quot;,
                &quot;MacAddress&quot;: &quot;02:42:ac:11:00:03&quot;,
                &quot;IPv4Address&quot;: &quot;172.17.0.3/16&quot;,
                &quot;IPv6Address&quot;: &quot;&quot;
            },
            &quot;712ee3e93f092a913c9adaad736693759c68854a7fd3f1ab041702049096a612&quot;: {
                &quot;Name&quot;: &quot;Alpine1&quot;,
                &quot;EndpointID&quot;: &quot;d2c522ee3d09a3df8bc21ab38052ebbdb1ffa2c22a7db5f8533a589725a79a33&quot;,
                &quot;MacAddress&quot;: &quot;02:42:ac:11:00:02&quot;,
                &quot;IPv4Address&quot;: &quot;172.17.0.2/16&quot;,
                &quot;IPv6Address&quot;: &quot;&quot;
            }
        },
        &quot;Options&quot;: {
            &quot;com.docker.network.bridge.default_bridge&quot;: &quot;true&quot;,
            &quot;com.docker.network.bridge.enable_icc&quot;: &quot;true&quot;,
            &quot;com.docker.network.bridge.enable_ip_masquerade&quot;: &quot;true&quot;,
            &quot;com.docker.network.bridge.host_binding_ipv4&quot;: &quot;0.0.0.0&quot;,
            &quot;com.docker.network.bridge.name&quot;: &quot;docker0&quot;,
            &quot;com.docker.network.driver.mtu&quot;: &quot;1500&quot;
        },
        &quot;Labels&quot;: {}
    }
]
</pre>

We can see Alpine1 and Alpine2 containers running on bridge network
Alpine1 is running on **172.17.0.2**
Alpine2 is running on **172.17.0.3**

Let's connect to Alpine1 container using **attach** command

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container attach Alpine1
/ # 
</pre>

The prompt changes to *#* to indicate that you are the root user within the container. Use the *ip addr show* command to show the network interfaces for alpine1 as they look from within the container:
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container attach Alpine1
/ # ip addr show
1: lo: &lt;LOOPBACK,UP,LOWER_UP&gt; mtu 65536 qdisc noqueue state UNKNOWN qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
46: eth0@if47: &lt;BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN&gt; mtu 1500 qdisc noqueue state UP 
    link/ether 02:42:ac:11:00:02 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.2/16 brd 172.17.255.255 scope global eth0
       valid_lft forever preferred_lft forever
/ # 
</pre>

The first interface is the loopback device. Ignore it for now. Notice that the second interface has the IP address **172.17.0.2**, which is the same address shown for Alpine1 in the previous step.


<pre>/ # ping -c 2 google.com
PING google.com (172.217.166.110): 56 data bytes
64 bytes from 172.217.166.110: seq=0 ttl=110 time=48.738 ms
64 bytes from 172.217.166.110: seq=1 ttl=110 time=48.324 ms
--- google.com ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 48.324/48.531/48.738 ms 
</pre>

Ping Alpine2(172.17.0.3) from Alpine1
We were able to ping Alpine2 from Alpine1
<pre>/ # ping -c 2 172.17.0.3
PING 172.17.0.3 (172.17.0.3): 56 data bytes
64 bytes from 172.17.0.3: seq=0 ttl=64 time=0.166 ms
64 bytes from 172.17.0.3: seq=1 ttl=64 time=0.286 ms

--- 172.17.0.3 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.166/0.226/0.286 ms
</pre>

Ping Alpine2 form Alpine1 using container name
<pre>/ # ping -c 2 Alpine2
ping: bad address &apos;Alpine2&apos;
</pre>

Detach from the container using detach sequence, CTRL + p CTRL + q (hold down CTRL and type p followed by q).



