![](https://www.docker.com/sites/default/files/mono_horizontal_large.png)

In order to install the program, you need to install Docker first 

# Installing Docker #
To install Docker follow the [docker website](https://www.docker.com/community-edition) instructions and [post-install](https://docs.docker.com/engine/installation/linux/linux-postinstall/) instructions. E.g. for Ubuntu:
```
$ sudo apt-get update
$ sudo apt-get install curl
$ sudo curl -sSL https://get.docker.com/ | sh
$ sudo groupadd docker                
$ sudo usermod -aG docker [username] # replace [username] with your user name
```
# Installing Muscle X program suite #
Run this command to install Muscle X programs on Docker
```
$ docker pull biocat/musclex
```
Download musclex.sh script from [Here](https://github.com/biocatiit/musclex/blob/master/musclex.sh)