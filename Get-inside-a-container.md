# What is happening inside a container

### Use top command to list out the processes running inside a container 
`docker container run top {containerName}`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container top mynginx
UID                 PID                 PPID                C                   STIME               TTY                 TIME                CMD
root                10030               10011               0                   16:31               ?                   00:00:00            nginx: master process nginx -g daemon off;
systemd+            10100               10030               0                   16:32               ?                   00:00:00            nginx: worker process</pre>


### Inspect command to look into the configuration of the container
inspect command will return all the configuration details of a container
`docker container inspect {containerId/containerName}`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container inspect mynginx 
[
    {
        &quot;Id&quot;: &quot;980055c02568dfe30fbdeedb2717d6fb209ba601428a8fc6118a94925cbaf9ba&quot;,
        &quot;Created&quot;: &quot;2020-06-23T11:01:59.913753834Z&quot;,
        &quot;Path&quot;: &quot;/docker-entrypoint.sh&quot;,
        &quot;Args&quot;: [
            &quot;nginx&quot;,
            &quot;-g&quot;,
            &quot;daemon off;&quot;
        ],
        &quot;State&quot;: {
            &quot;Status&quot;: &quot;running&quot;,
            &quot;Running&quot;: true,
            &quot;Paused&quot;: false,
            &quot;Restarting&quot;: false,
            &quot;OOMKilled&quot;: false,
            &quot;Dead&quot;: false,
            &quot;Pid&quot;: 10030,
            &quot;ExitCode&quot;: 0,
            &quot;Error&quot;: &quot;&quot;,
            &quot;StartedAt&quot;: &quot;2020-06-23T11:02:00.327241933Z&quot;,
            &quot;FinishedAt&quot;: &quot;0001-01-01T00:00:00Z&quot;
        },
        &quot;Image&quot;: &quot;sha256:2622e6cca7ebbb6e310743abce3fc47335393e79171b9d76ba9d4f446ce7b163&quot;,
        &quot;ResolvConfPath&quot;: &quot;/var/lib/docker/containers/980055c02568dfe30fbdeedb2717d6fb209ba601428a8fc6118a94925cbaf9ba/resolv.conf&quot;,
        &quot;HostnamePath&quot;: &quot;/var/lib/docker/containers/980055c02568dfe30fbdeedb2717d6fb209ba601428a8fc6118a94925cbaf9ba/hostname&quot;,
        &quot;HostsPath&quot;: &quot;/var/lib/docker/containers/980055c02568dfe30fbdeedb2717d6fb209ba601428a8fc6118a94925cbaf9ba/hosts&quot;,
        &quot;LogPath&quot;: &quot;/var/lib/docker/containers/980055c02568dfe30fbdeedb2717d6fb209ba601428a8fc6118a94925cbaf9ba/980055c02568dfe30fbdeedb2717d6fb209ba601428a8fc6118a94925cbaf9ba-json.log&quot;,
        &quot;Name&quot;: &quot;/mynginx&quot;,
        &quot;RestartCount&quot;: 0,
        &quot;Driver&quot;: &quot;overlay2&quot;,
        &quot;Platform&quot;: &quot;linux&quot;,
        &quot;MountLabel&quot;: &quot;&quot;,
        &quot;ProcessLabel&quot;: &quot;&quot;,
        &quot;AppArmorProfile&quot;: &quot;docker-default&quot;,
        &quot;ExecIDs&quot;: null,
        &quot;HostConfig&quot;: {
            &quot;Binds&quot;: null,
            &quot;ContainerIDFile&quot;: &quot;&quot;,
            &quot;LogConfig&quot;: {
                &quot;Type&quot;: &quot;json-file&quot;,
                &quot;Config&quot;: {}
            },
            &quot;NetworkMode&quot;: &quot;default&quot;,
            &quot;PortBindings&quot;: {
                &quot;80/tcp&quot;: [
                    {
                        &quot;HostIp&quot;: &quot;&quot;,
                        &quot;HostPort&quot;: &quot;80&quot;
                    }
                ]
            },
            &quot;RestartPolicy&quot;: {
                &quot;Name&quot;: &quot;no&quot;,
                &quot;MaximumRetryCount&quot;: 0
            },
            &quot;AutoRemove&quot;: false,
            &quot;VolumeDriver&quot;: &quot;&quot;,
            &quot;VolumesFrom&quot;: null,
            &quot;CapAdd&quot;: null,
            &quot;CapDrop&quot;: null,
            &quot;Capabilities&quot;: null,
            &quot;Dns&quot;: [],
            &quot;DnsOptions&quot;: [],
            &quot;DnsSearch&quot;: [],
            &quot;ExtraHosts&quot;: null,
            &quot;GroupAdd&quot;: null,
            &quot;IpcMode&quot;: &quot;private&quot;,
            &quot;Cgroup&quot;: &quot;&quot;,
            &quot;Links&quot;: null,
            &quot;OomScoreAdj&quot;: 0,
            &quot;PidMode&quot;: &quot;&quot;,
            &quot;Privileged&quot;: false,
            &quot;PublishAllPorts&quot;: false,
            &quot;ReadonlyRootfs&quot;: false,
            &quot;SecurityOpt&quot;: null,
            &quot;UTSMode&quot;: &quot;&quot;,
            &quot;UsernsMode&quot;: &quot;&quot;,
            &quot;ShmSize&quot;: 67108864,
            &quot;Runtime&quot;: &quot;runc&quot;,
            &quot;ConsoleSize&quot;: [
                0,
                0
            ],
            &quot;Isolation&quot;: &quot;&quot;,
            &quot;CpuShares&quot;: 0,
            &quot;Memory&quot;: 0,
            &quot;NanoCpus&quot;: 0,
            &quot;CgroupParent&quot;: &quot;&quot;,
            &quot;BlkioWeight&quot;: 0,
            &quot;BlkioWeightDevice&quot;: [],
            &quot;BlkioDeviceReadBps&quot;: null,
            &quot;BlkioDeviceWriteBps&quot;: null,
            &quot;BlkioDeviceReadIOps&quot;: null,
            &quot;BlkioDeviceWriteIOps&quot;: null,
            &quot;CpuPeriod&quot;: 0,
            &quot;CpuQuota&quot;: 0,
            &quot;CpuRealtimePeriod&quot;: 0,
            &quot;CpuRealtimeRuntime&quot;: 0,
            &quot;CpusetCpus&quot;: &quot;&quot;,
            &quot;CpusetMems&quot;: &quot;&quot;,
            &quot;Devices&quot;: [],
            &quot;DeviceCgroupRules&quot;: null,
            &quot;DeviceRequests&quot;: null,
            &quot;KernelMemory&quot;: 0,
            &quot;KernelMemoryTCP&quot;: 0,
            &quot;MemoryReservation&quot;: 0,
            &quot;MemorySwap&quot;: 0,
            &quot;MemorySwappiness&quot;: null,
            &quot;OomKillDisable&quot;: false,
            &quot;PidsLimit&quot;: null,
            &quot;Ulimits&quot;: null,
            &quot;CpuCount&quot;: 0,
            &quot;CpuPercent&quot;: 0,
            &quot;IOMaximumIOps&quot;: 0,
            &quot;IOMaximumBandwidth&quot;: 0,
            &quot;MaskedPaths&quot;: [
                &quot;/proc/asound&quot;,
                &quot;/proc/acpi&quot;,
                &quot;/proc/kcore&quot;,
                &quot;/proc/keys&quot;,
                &quot;/proc/latency_stats&quot;,
                &quot;/proc/timer_list&quot;,
                &quot;/proc/timer_stats&quot;,
                &quot;/proc/sched_debug&quot;,
                &quot;/proc/scsi&quot;,
                &quot;/sys/firmware&quot;
            ],
            &quot;ReadonlyPaths&quot;: [
                &quot;/proc/bus&quot;,
                &quot;/proc/fs&quot;,
                &quot;/proc/irq&quot;,
                &quot;/proc/sys&quot;,
                &quot;/proc/sysrq-trigger&quot;
            ]
        },
        &quot;GraphDriver&quot;: {
            &quot;Data&quot;: {
                &quot;LowerDir&quot;: &quot;/var/lib/docker/overlay2/ffe896d448ab9a7c3f3784b09d5ad5a69bd4d097bae4f38ad69524cb26c6ae4c-init/diff:/var/lib/docker/overlay2/0a755893284a121ffe6175b6c32fa294265e398a62de3c6972df440b7e29f0f9/diff:/var/lib/docker/overlay2/23136e22714301b6ef187df970a65a795ac1fb1e9d361b59b98acd371b7b144c/diff:/var/lib/docker/overlay2/36a4ff3967798a90044811ebafe50b317087f600c9577655b86c88b806cbdb78/diff:/var/lib/docker/overlay2/0cf55471fe0b19c1fd8bbbcaa368178b60b2716302774ce0a1c46fb6c0b5e1de/diff:/var/lib/docker/overlay2/47e48849f502fdb398f8a6449184496a5d4e7a1ed24fb06da90bdaea4b2515c2/diff&quot;,
                &quot;MergedDir&quot;: &quot;/var/lib/docker/overlay2/ffe896d448ab9a7c3f3784b09d5ad5a69bd4d097bae4f38ad69524cb26c6ae4c/merged&quot;,
                &quot;UpperDir&quot;: &quot;/var/lib/docker/overlay2/ffe896d448ab9a7c3f3784b09d5ad5a69bd4d097bae4f38ad69524cb26c6ae4c/diff&quot;,
                &quot;WorkDir&quot;: &quot;/var/lib/docker/overlay2/ffe896d448ab9a7c3f3784b09d5ad5a69bd4d097bae4f38ad69524cb26c6ae4c/work&quot;
            },
            &quot;Name&quot;: &quot;overlay2&quot;
        },
        &quot;Mounts&quot;: [],
        &quot;Config&quot;: {
            &quot;Hostname&quot;: &quot;980055c02568&quot;,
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
            &quot;Image&quot;: &quot;nginx&quot;,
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
        &quot;NetworkSettings&quot;: {
            &quot;Bridge&quot;: &quot;&quot;,
            &quot;SandboxID&quot;: &quot;25b28d17d81a8db390bf16f80990edcefecad594c8915337c8da87c9e2096b6b&quot;,
            &quot;HairpinMode&quot;: false,
            &quot;LinkLocalIPv6Address&quot;: &quot;&quot;,
            &quot;LinkLocalIPv6PrefixLen&quot;: 0,
            &quot;Ports&quot;: {
                &quot;80/tcp&quot;: [
                    {
                        &quot;HostIp&quot;: &quot;0.0.0.0&quot;,
                        &quot;HostPort&quot;: &quot;80&quot;
                    }
                ]
            },
            &quot;SandboxKey&quot;: &quot;/var/run/docker/netns/25b28d17d81a&quot;,
            &quot;SecondaryIPAddresses&quot;: null,
            &quot;SecondaryIPv6Addresses&quot;: null,
            &quot;EndpointID&quot;: &quot;85d81e74eb874e1b1e802573ac7bde0f9191cce6726490fb99ebadd14cfc127e&quot;,
            &quot;Gateway&quot;: &quot;172.17.0.1&quot;,
            &quot;GlobalIPv6Address&quot;: &quot;&quot;,
            &quot;GlobalIPv6PrefixLen&quot;: 0,
            &quot;IPAddress&quot;: &quot;172.17.0.2&quot;,
            &quot;IPPrefixLen&quot;: 16,
            &quot;IPv6Gateway&quot;: &quot;&quot;,
            &quot;MacAddress&quot;: &quot;02:42:ac:11:00:02&quot;,
            &quot;Networks&quot;: {
                &quot;bridge&quot;: {
                    &quot;IPAMConfig&quot;: null,
                    &quot;Links&quot;: null,
                    &quot;Aliases&quot;: null,
                    &quot;NetworkID&quot;: &quot;f8a99ba4036f12b7347e6b7792f04b4f4e95d26b967f50204cc55566d7bc8301&quot;,
                    &quot;EndpointID&quot;: &quot;85d81e74eb874e1b1e802573ac7bde0f9191cce6726490fb99ebadd14cfc127e&quot;,
                    &quot;Gateway&quot;: &quot;172.17.0.1&quot;,
                    &quot;IPAddress&quot;: &quot;172.17.0.2&quot;,
                    &quot;IPPrefixLen&quot;: 16,
                    &quot;IPv6Gateway&quot;: &quot;&quot;,
                    &quot;GlobalIPv6Address&quot;: &quot;&quot;,
                    &quot;GlobalIPv6PrefixLen&quot;: 0,
                    &quot;MacAddress&quot;: &quot;02:42:ac:11:00:02&quot;,
                    &quot;DriverOpts&quot;: null
                }
            }
        }
    }
]
</pre>

### Get performance statistics
stats command is used to get the performance statistics of all the containers running on the host
`docker container stats`
<pre>CONTAINER ID        NAME                CPU %               MEM USAGE / LIMIT     MEM %               NET I/O             BLOCK I/O           PIDS
980055c02568        mynginx             0.00%               2.859MiB / 6.597GiB   0.04%               3.85kB / 0B         0B / 8.19kB         2
</pre>


### Getting inside a container and executing some commands
Till now we are just spinning up containers. Now let's get inside a container and execute few commands
**Using it flag**
We can get inside a container while running `docker container run -it -p 80:80 --name MyNginx2 nginx bash`
i-> interactive
t -> tls
`docker container run -it -p 80:80 --name MyNginx2 nginx bash` -> we are running nginx container and getting into its bash  

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run -it -p 80:80 --name MyNginx2 nginx bash
root@e8b3a17b8007:/# 
</pre>
Lets run few simple commands inside the container
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container run -it -p 80:80 --name MyNginx2 nginx bash
root@e8b3a17b8007:/# uname -a
Linux e8b3a17b8007 5.4.0-37-generic #41-Ubuntu SMP Wed Jun 3 18:57:02 UTC 2020 x86_64 GNU/Linux
root@e8b3a17b8007:/# ls 
bin  boot  dev	docker-entrypoint.d  docker-entrypoint.sh  etc	home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var</pre>

If look user name root@e8b3a17b8007 it is nothing but container Id.
**How to come out of bash prompt of the container** exit
Once you come out of the containers execute `docker container ls -a`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                          PORTS                NAMES
e8b3a17b8007        nginx               &quot;/docker-entrypoint.…&quot;   7 minutes ago       Exited (0) About a minute ago                        MyNginx2
b713fbf7b6d2        nginx               &quot;/docker-entrypoint.…&quot;   9 minutes ago       Up 9 minutes                    0.0.0.0:81-&gt;80/tcp   MyNginx1</pre>

**Why did the container stopped?**
Container stopped because we changed the entry point to bash prompt once we exit it the container stops

### How to get inside a running container
Use exec command to access running containers `docker container exec -it MyNginx1 bash
`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                NAMES
b713fbf7b6d2        nginx               &quot;/docker-entrypoint.…&quot;   20 minutes ago      Up 20 minutes       0.0.0.0:81-&gt;80/tcp   MyNginx1
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container exec -it MyNginx1 bash
root@b713fbf7b6d2:/# ls 
bin  boot  dev	docker-entrypoint.d  docker-entrypoint.sh  etc	home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
root@b713fbf7b6d2:/# uname -a
Linux b713fbf7b6d2 5.4.0-37-generic #41-Ubuntu SMP Wed Jun 3 18:57:02 UTC 2020 x86_64 GNU/Linux
root@b713fbf7b6d2:/# 
</pre>

### Start a stopped container
Use start command to start a stopped container with ai flag`docker container start -ai {containerId}
`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container ls -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                      PORTS               NAMES
e8b3a17b8007        nginx               &quot;/docker-entrypoint.…&quot;   20 minutes ago      Exited (0) 14 minutes ago                       MyNginx2
b713fbf7b6d2        nginx               &quot;/docker-entrypoint.…&quot;   22 minutes ago      Exited (0) 15 seconds ago                       MyNginx1
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ 
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker container start -ai e8b
root@e8b3a17b8007:/# ls 
bin  boot  dev	docker-entrypoint.d  docker-entrypoint.sh  etc	home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var</pre>
