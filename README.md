# Multi-Distro Linux Project

A four-node Linux environment built on VirtualBox to compare how different distributions handle networking, firewalling and remote administration. The nodes run Ubuntu Desktop, Ubuntu Server, Fedora and Linux Mint on a shared NAT Network with static IPv4 addresses.

![Network topology](images/01-topology-diagram.png)

## Goals

I wanted to run four distributions side by side and manage them as one small network. That meant configuring hostnames, static addressing, firewalls and SSH on every node, comparing apt on the Debian family with dnf on Fedora, and observing how default firewall behavior differs between ufw and firewalld.

## Environment

All four virtual machines run on VirtualBox with 5 GB of RAM, 2 vCPUs and a 10 GB virtual disk each. They share one NAT Network, subnet 10.0.2.0/24, and every node uses the interface enp0s3.

**ubuntu-desktop**
Ubuntu Desktop, kernel 7.0.0-44-generic, address 10.0.2.101, firewall ufw.

**ubuntu-server**
Ubuntu Server without a graphical interface, kernel 7.0.0-44-generic, address 10.0.2.104, firewall ufw.

**fedora**
Fedora Workstation, kernel 7.1.13-200.fc44.x86_64, address 10.0.2.106, firewall firewalld.

**linuxmint**
Linux Mint, kernel 7.0.0-44-generic, address 10.0.2.107, firewall ufw.

![All four virtual machines running](images/02-vms-running.png)

![Hostname, IP address and kernel on each node](images/03-vms-hostname-ip-kernel.png)

## Configuration

Every node has a custom hostname and a static IPv4 address on enp0s3, all within the same subnet. Each firewall is enabled and managed from the command line, SSH is enabled with sshd listening on port 22, and system updates were applied with apt on the Ubuntu-based systems and dnf on Fedora.

The commands used to verify the setup on each node:

```
hostname
ip -br a
uname -r
```

## Connectivity

Connectivity between nodes was verified with ping from Ubuntu Desktop and from Fedora to the other nodes, with no packet loss.

```
ping -c 3 10.0.2.104
```

![Ping from Ubuntu Desktop](images/04-ping-ubuntu-desktop.png)

![Ping from Fedora](images/05-ping-fedora.png)

## Remote access

An SSH session from Ubuntu Desktop to Ubuntu Server succeeded, and running hostname inside the session confirmed it was executing on the server.

```
ssh <user>@10.0.2.104
hostname
```

![SSH session to Ubuntu Server](images/06-ssh-session.png)

## Firewall comparison

### ufw on the Ubuntu-based systems

Ubuntu Server, Ubuntu Desktop and Linux Mint all report an active firewall with a default policy of denying incoming traffic and allowing outgoing traffic.

```
sudo ufw status verbose
```

![ufw on Ubuntu Server](images/07-ufw-ubuntu-server.png)

![ufw on Ubuntu Desktop](images/08-ufw-ubuntu-desktop.png)

![ufw on Linux Mint](images/09-ufw-mint.png)

### firewalld on Fedora

Fedora uses firewalld with zones. Its active zone leaves ports 1025 to 65535 open.

```
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
```

![firewalld on Fedora](images/10-firewalld-fedora.png)

## Listening services

The command ss shows which services accept connections on each node.

```
sudo ss -tlnp
```

On every node, sshd listens on port 22. On Fedora, cupsd on port 631 and systemd-resolved on port 53 listen on loopback addresses only. systemd-resolved also listens on port 5355 on all interfaces, which falls inside the range the default zone leaves open.

![Listening services on Fedora](images/11-ss-listening-fedora.png)

![Listening services on Ubuntu Server](images/12-ss-listening-ubuntu-server.png)

## Testing default firewall behavior

To compare firewall behavior independently of the services running on each node, I tested TCP connections from Ubuntu Desktop with netcat.

```
nc -zv -w 3 <target-ip> <port>
```

A connection to port 22 on Ubuntu Server succeeded, since sshd listens there and ufw allows it. A connection to port 8080 on Ubuntu Server, where nothing listens, timed out, which is consistent with ufw dropping unsolicited incoming traffic. The same test against port 8080 on Fedora returned connection refused, meaning the packet reached the host and the host answered that nothing listens. A connection to port 5355 on Fedora succeeded, so systemd-resolved is reachable from another node.

I also ran a local test from Ubuntu Server against its own address on port 5355, which succeeded. That test shows a service accepts connections on that port and does not exercise the firewall, so it is not part of the comparison. Only TCP was tested.

![Port 22 on Ubuntu Server](images/13-nc-port-22-server.png)

![Port 8080 on Fedora](images/14-nc-port-8080-fedora-refused.png)

![Port 5355 on Fedora from Ubuntu Desktop](images/15-nc-port-5355-fedora-from-ubuntu-desktop.png)

![Port 5355 on Ubuntu Server, local test](images/16-nc-port-5355-ubuntu-server-local.png)

## Command reference

All the commands used in this project, in one place.

```
# Identity and addressing
hostname
ip -br a
uname -r

# Connectivity
ping -c 3 <target-ip>

# Remote access
ssh <user>@<target-ip>

# Firewall on Ubuntu Server, Ubuntu Desktop and Linux Mint
sudo ufw status verbose

# Firewall on Fedora
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all

# Listening services
sudo ss -tlnp

# TCP connection tests
nc -zv -w 3 <target-ip> <port>
```

## Observations

The same network produced different default exposure. Fedora's default zone allows a wide range of high ports, while the ufw configuration on the Ubuntu-based systems denies incoming traffic unless a rule allows it. This comes from each distribution's default configuration and is not a vulnerability introduced by this project.

Two details remain unexplained. A connection from Ubuntu Desktop to port 5355 on Ubuntu Server was refused even though the server accepts connections on that port locally, and I did not investigate it further. Ubuntu Desktop also shows two IPv4 addresses on enp0s3, 10.0.2.101 and 10.0.2.3, and the second one was observed but not changed.

## Security considerations

Connectivity and security are separate problems. Getting nodes to communicate is the first step, and controlling which traffic each node accepts is where access control begins. A wide open port range is reasonable on a desktop and a risk on a server.

## Next steps

The next phase covers SSH key-based authentication with password login disabled, tighter firewall rules on each node including restricting SSH to known addresses, Bash automation for the configuration, and centralized configuration management with Ansible.
