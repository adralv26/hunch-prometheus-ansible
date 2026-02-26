# hunch-prometheus-ansible
Documentation for my Raspberry Pi ansible scripts + guide for setting up pis

## Step 1. Prepare the Raspberry Pis
Use the Raspberry Pi Imager to install a desired OS (we used Raspbian).

After setup, install docker using `curl -sSL https://get.docker.com | sh` and `install python with apt-get isntall python3`
> We will be using docker compose on the pis to manage containers, which is autmatically installed with docker

Lastly, install the desired containers (i.e. prometheus and grafana) from a package that supports arm 

> Can be done from dockerhub or a github repo, we cloned `https://github.com/sighmon/prometheus-grafana-raspberry-pi`

## Step 2. Prepare your ansible host
Use a separate device on a linux-based OS (or other that is supported according to Ansible documentation) to install python and ansible with apt-get install
> Create proper directory to store config file, inventory file, and playbooks

Follow official Ansible documentation to ensure the correct steps are done
> Make sure to note the ip addresses (or create static addresses) of all of your devices on the LAN to properly create the inventory

Follow documentation for the docker compose module to create a playbook that can manage our containers (example given) 😊

### Commands for Ansible

ansible {group} -m ping --- pings specified group using ssh (can be used to test connectivity)
ansible-playbook {playbook location} {group} --- runs a specified playbook for the specified group
