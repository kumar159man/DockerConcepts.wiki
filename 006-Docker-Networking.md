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


### Running containers on user defined bridge network
Create a network by using `docker network create --driver bridge {networkName}`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker network create --driver bridge alpine-net
6c0fd3e79a76b2fb824ff40a4ec22c74851cafde2287b8887a2c9d59abcf6ad1
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker network ls
NETWORK ID          NAME                DRIVER              SCOPE
6c0fd3e79a76        alpine-net          bridge              local
f8a99ba4036f        bridge              bridge              local
bec1eef57b3e        host                host                local
089bdeef8327        none                null                local
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ 
</pre>

Let's inspect allpine-net network
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker network inspect alpine-net 
[
    {
        &quot;Name&quot;: &quot;alpine-net&quot;,
        &quot;Id&quot;: &quot;6c0fd3e79a76b2fb824ff40a4ec22c74851cafde2287b8887a2c9d59abcf6ad1&quot;,
        &quot;Created&quot;: &quot;2020-06-24T11:22:00.329100215+05:30&quot;,
        &quot;Scope&quot;: &quot;local&quot;,
        &quot;Driver&quot;: &quot;bridge&quot;,
        &quot;EnableIPv6&quot;: false,
        &quot;IPAM&quot;: {
            &quot;Driver&quot;: &quot;default&quot;,
            &quot;Options&quot;: {},
            &quot;Config&quot;: [
                {
                    &quot;Subnet&quot;: &quot;172.18.0.0/16&quot;,
                    &quot;Gateway&quot;: &quot;172.18.0.1&quot;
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
        &quot;Containers&quot;: {},
        &quot;Options&quot;: {},
        &quot;Labels&quot;: {}
    }
]
</pre>
Notice that this network’s gateway is 172.18.0.1, as opposed to the default bridge network, whose gateway is 172.17.0.1.

Let's run few containers on this network. While running the container we can use --network flag to specify the network by running `docker container run -itd --network {networkName} --name {containerName} alpine ash
` command
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run -itd --network alpine-net --name Alpine1 alpine ash
1b88c6d2f54efe55d50d230e951d1ae909cc9bfea6d7774bd6173bd8cb09f4aa
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run -itd --network alpine-net --name Alpine2 alpine ash
4957f185e58fe63aa272ac15b2d2700d93799430f893ce3f127ad8360a02d90b
</pre>

Let's start two more containers on default bridge network
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run -itd --name Alpine3 alpine ash
60d6c0750af35ef5d6ec9c3173b5177985045a93b341b80b9405ca173bd31515
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run -itd --name Alpine4 alpine ash
601022d824091725c47e574e8e3a1d0eec524d505051d16bec5b0e077533bbb0
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$</pre>

Now let's connect Alpine4 container to alpine-net bridge network
`docker network connect {networkName} {containerName}
`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker network connect alpine-net Alpine4
</pre>

Let's inspect bridge and alpne-net networks
**bridge**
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
            &quot;601022d824091725c47e574e8e3a1d0eec524d505051d16bec5b0e077533bbb0&quot;: {
                &quot;Name&quot;: &quot;Alpine4&quot;,
                &quot;EndpointID&quot;: &quot;37b225ef9cfaa3cbd9adf032c97c1ce6fa97785069f7ab6cfe521fcecdd05a27&quot;,
                &quot;MacAddress&quot;: &quot;02:42:ac:11:00:03&quot;,
                &quot;IPv4Address&quot;: &quot;172.17.0.3/16&quot;,
                &quot;IPv6Address&quot;: &quot;&quot;
            },
            &quot;60d6c0750af35ef5d6ec9c3173b5177985045a93b341b80b9405ca173bd31515&quot;: {
                &quot;Name&quot;: &quot;Alpine3&quot;,
                &quot;EndpointID&quot;: &quot;143717bb65260ceffff8959319bd455bc7fc7660f68562745c6872721e9db8a1&quot;,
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

**alpine-net**
<pre>[
    {
        &quot;Name&quot;: &quot;alpine-net&quot;,
        &quot;Id&quot;: &quot;6c0fd3e79a76b2fb824ff40a4ec22c74851cafde2287b8887a2c9d59abcf6ad1&quot;,
        &quot;Created&quot;: &quot;2020-06-24T11:22:00.329100215+05:30&quot;,
        &quot;Scope&quot;: &quot;local&quot;,
        &quot;Driver&quot;: &quot;bridge&quot;,
        &quot;EnableIPv6&quot;: false,
        &quot;IPAM&quot;: {
            &quot;Driver&quot;: &quot;default&quot;,
            &quot;Options&quot;: {},
            &quot;Config&quot;: [
                {
                    &quot;Subnet&quot;: &quot;172.18.0.0/16&quot;,
                    &quot;Gateway&quot;: &quot;172.18.0.1&quot;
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
            &quot;1b88c6d2f54efe55d50d230e951d1ae909cc9bfea6d7774bd6173bd8cb09f4aa&quot;: {
                &quot;Name&quot;: &quot;Alpine1&quot;,
                &quot;EndpointID&quot;: &quot;e92a9e8a81686cb16c7f69acb96669b4c7110e92e70c621d6c0a9e9bbb0f651f&quot;,
                &quot;MacAddress&quot;: &quot;02:42:ac:12:00:02&quot;,
                &quot;IPv4Address&quot;: &quot;172.18.0.2/16&quot;,
                &quot;IPv6Address&quot;: &quot;&quot;
            },
            &quot;4957f185e58fe63aa272ac15b2d2700d93799430f893ce3f127ad8360a02d90b&quot;: {
                &quot;Name&quot;: &quot;Alpine2&quot;,
                &quot;EndpointID&quot;: &quot;076c70d0a7e0132e748ccae216beda4f21234bd866fc17e35fd15ed9ef9c4d0f&quot;,
                &quot;MacAddress&quot;: &quot;02:42:ac:12:00:03&quot;,
                &quot;IPv4Address&quot;: &quot;172.18.0.3/16&quot;,
                &quot;IPv6Address&quot;: &quot;&quot;
            },
            &quot;601022d824091725c47e574e8e3a1d0eec524d505051d16bec5b0e077533bbb0&quot;: {
                &quot;Name&quot;: &quot;Alpine4&quot;,
                &quot;EndpointID&quot;: &quot;1e5c3c36a42e4f9ecdb4c831d121eb4da53e95a59a95224b74acb03cde432912&quot;,
                &quot;MacAddress&quot;: &quot;02:42:ac:12:00:04&quot;,
                &quot;IPv4Address&quot;: &quot;172.18.0.4/16&quot;,
                &quot;IPv6Address&quot;: &quot;&quot;
            }
        },
        &quot;Options&quot;: {},
        &quot;Labels&quot;: {}
    }
]
</pre>

**Observations**
* In bridge network Alpine3 and Alpine4 containers are running
Alpine3: 172.17.0.2
Alpine4: 172.17.0.3

* In alpine-net network Alpine3 and Alpine4 containers are running
Alpine1: 172.18.0.2
Alpine2: 172.18.0.3
Alpine4: 172.18.0.4

* Alpine4 is running up in both the networks with different ips

Lets check whether these containers are running or not
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
601022d82409        alpine              &quot;ash&quot;               18 minutes ago      Up 18 minutes                           Alpine4
60d6c0750af3        alpine              &quot;ash&quot;               18 minutes ago      Up 18 minutes                           Alpine3
4957f185e58f        alpine              &quot;ash&quot;               19 minutes ago      Up 19 minutes                           Alpine2
1b88c6d2f54e        alpine              &quot;ash&quot;               19 minutes ago      Up 19 minutes                           Alpine1
</pre>


On user-defined networks like alpine-net, containers can not only communicate by IP address, but can also resolve a container name to an IP address. This capability is called automatic service discovery. Let’s connect to Alpine1 and test this out. Alpine1 should be able to resolve Alpine2 and Alpine4 (and Alpine1, itself) to IP addresses.

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container attach Alpine1
/ # ping -c 2 Alpine1
PING Alpine1 (172.18.0.2): 56 data bytes
64 bytes from 172.18.0.2: seq=0 ttl=64 time=0.059 ms
64 bytes from 172.18.0.2: seq=1 ttl=64 time=0.164 ms

--- Alpine1 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.059/0.111/0.164 ms
/ # ping -c 2 Alpine2
PING Alpine2 (172.18.0.3): 56 data bytes
64 bytes from 172.18.0.3: seq=0 ttl=64 time=0.077 ms
64 bytes from 172.18.0.3: seq=1 ttl=64 time=0.199 ms

--- Alpine2 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.077/0.138/0.199 ms
/ # ping -c 2 Alpine4
PING Alpine4 (172.18.0.4): 56 data bytes
64 bytes from 172.18.0.4: seq=0 ttl=64 time=0.234 ms
64 bytes from 172.18.0.4: seq=1 ttl=64 time=0.202 ms

--- Alpine4 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.202/0.218/0.234 ms
</pre>

From Alpine1 lets ping Alpine3
<pre>/ # ping -c 2 Alpine3
ping: bad address &apos;Alpine3&apos;
</pre>

Since Alpine3 is not into alpine-net network so we should not be able to ping Alpine 2

Lets detach from Alpine1 and attach to Alpine4
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container attach Alpine4
/ # ping -c 2 Alpine1
PING Alpine1 (172.18.0.2): 56 data bytes
64 bytes from 172.18.0.2: seq=0 ttl=64 time=0.042 ms
64 bytes from 172.18.0.2: seq=1 ttl=64 time=0.196 ms

--- Alpine1 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.042/0.119/0.196 ms
/ # ping -c 2 Alpine2
PING Alpine2 (172.18.0.3): 56 data bytes
64 bytes from 172.18.0.3: seq=0 ttl=64 time=0.121 ms
64 bytes from 172.18.0.3: seq=1 ttl=64 time=0.197 ms

--- Alpine2 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.121/0.159/0.197 ms
/ # ping -c 2 Alpine4
PING Alpine4 (172.18.0.4): 56 data bytes
64 bytes from 172.18.0.4: seq=0 ttl=64 time=0.094 ms
64 bytes from 172.18.0.4: seq=1 ttl=64 time=0.180 ms

--- Alpine4 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.094/0.137/0.180 ms
</pre>

Ping Alpine3 from Alpine4
<pre>/ # ping -c 2 Alpine3
ping: bad address &apos;Alpine3&apos;
/ # 
</pre>
If we ping Ip address of Alpine3
<pre>/ # ping -c 2 172.17.0.2
PING 172.17.0.2 (172.17.0.2): 56 data bytes
64 bytes from 172.17.0.2: seq=0 ttl=64 time=0.474 ms
64 bytes from 172.17.0.2: seq=1 ttl=64 time=0.064 ms

--- 172.17.0.2 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.064/0.269/0.474 ms
</pre>

### Disconnect container from a network
Let's disconnect Alpine4 from bridge network by using `docker network disconnect {networkName} {containerId}`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker network disconnect bridge Alpine4
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker network inspect bridge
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
            &quot;60d6c0750af35ef5d6ec9c3173b5177985045a93b341b80b9405ca173bd31515&quot;: {
                &quot;Name&quot;: &quot;Alpine3&quot;,
                &quot;EndpointID&quot;: &quot;143717bb65260ceffff8959319bd455bc7fc7660f68562745c6872721e9db8a1&quot;,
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

