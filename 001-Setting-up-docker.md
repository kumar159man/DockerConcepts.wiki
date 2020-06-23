# Setting up docker Community Edition on Linux
Docker can be installed through package manager, In order to get the latest version use shell script provided at https://get.docker.com/


### Run following commands in terminal
1. curl -fsSL https://get.docker.com -o get-docker.sh
2. sh get-docker.sh

Once docker set is complete it will ask for adding user to docker group. Advantage of adding user to the docker group is that sudo will be not required for each and every docker command

Command to add user to docker group
**sudo usermod -aG docker {username}**

After adding user close the terminal and launch a terminal

### Check docker is properly setup or not
run **command docker version**

If below output is observed then docker is successfully setup in the machine
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ docker version
Client: Docker Engine - Community
 Version:           19.03.12
 API version:       1.40
 Go version:        go1.13.10
 Git commit:        48a66213fe
 Built:             Mon Jun 22 15:45:44 2020
 OS/Arch:           linux/amd64
 Experimental:      false

Server: Docker Engine - Community
 Engine:
  Version:          19.03.12
  API version:      1.40 (minimum version 1.12)
  Go version:       go1.13.10
  Git commit:       48a66213fe
  Built:            Mon Jun 22 15:44:15 2020
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          1.2.13
  GitCommit:        7ad184331fa3e55e52b890ea95e65ba581ae3429
 runc:
  Version:          1.0.0-rc10
  GitCommit:        dc9208a3303feef5b3839f4323d9beb36df0a9dd
 docker-init:
  Version:          0.18.0
  GitCommit:        fec3683
</pre>



