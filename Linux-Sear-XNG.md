sudo nano /etc/resolv.conf

nameserver 8.8.8.8
nameserver 1.1.1.1
namerserver 9.9.9.9

ubuntu logout sudo pkill -u username

etc/iptables


Installing Docker on Kali Linux
Table of Contents

To install Docker on Kali you need to remember that there is already a package named “docker”, therefore Docker has to be installed under a different name. If you install docker you will not end up with the container version. The version we will be installing is named docker.io. All commands are the same however, so running docker on the command line will be the appropriate command:

 sudo apt update

sudo apt install -y docker.io

sudo systemctl enable docker --now

 docker


You can now get started with using docker, with sudo. If you want to add yourself to the docker group to use docker without sudo, an additional step is needed:

sudo usermod -aG docker $USER


The final thing is to logout and in again.

If you would like to use a Kali Docker image, we have a doc page for that here.

How to use it

    Install docker
    Install docker-compose (be sure that docker-compose version is at least 1.9.0)
    Get searxng-docker

    cd /usr/local
    git clone https://github.com/searxng/searxng-docker.git
    cd searxng-docker

    Edit the .env file to set the hostname and an email
    Generate the secret key sed -i "s|ultrasecretkey|$(openssl rand -hex 32)|g" searxng/settings.yml
    Edit the searxng/settings.yml file according to your need
    Check everything is working: docker-compose up
    Run SearXNG in the background: docker-compose up -d
