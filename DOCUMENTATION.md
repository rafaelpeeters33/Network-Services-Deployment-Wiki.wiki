**S2.03 - NETWORK INSTALLATION**

**Rafael PEETERS & Antonin CARPENTIER**

June 2026

# INSTALLING A NEXTCLOUD ENVIRONMENT - DOCUMENTATION

[**MAIN PAGE**](https://gitlab-ce.iut.u-bordeaux.fr/rsarrazainpe/s2.03-installation-reseau/-/wikis/MAINPAGE) | [**TUTORIAL**](https://gitlab-ce.iut.u-bordeaux.fr/rsarrazainpe/s2.03-installation-reseau/-/wikis/MAINPAGE/TUTORIAL)

---

This documentation provides in-depth explanations of the technologies used in our project, as to aid you in understanding and completing all parts of the tutorial. It can be read independently from it, but there are also links in the tutorial sending you to some key parts.

---

## SUMMARY

* [1/ NEMU - VIRTUAL ENVIRONMENT](#1-nemu---virtual-environment)
* [2/ NETWORKS](https://gitlab-ce.iut.u-bordeaux.fr/rsarrazainpe/s2.03-installation-reseau/-/wikis/MAINPAGE/DOCUMENTATION#2-networks)
* [3/ THE SUDO COMMAND](https://gitlab-ce.iut.u-bordeaux.fr/rsarrazainpe/s2.03-installation-reseau/-/wikis/MAINPAGE/DOCUMENTATION#3-the-sudo-command)
* [4/ NETWORK CONFIGURATION](https://gitlab-ce.iut.u-bordeaux.fr/rsarrazainpe/s2.03-installation-reseau/-/wikis/MAINPAGE/DOCUMENTATION#4-network-configuration)
* [5/ PACKAGE MANAGEMENT](https://gitlab-ce.iut.u-bordeaux.fr/rsarrazainpe/s2.03-installation-reseau/-/wikis/MAINPAGE/DOCUMENTATION#5-package-management)
* [6/ NEXTCLOUD](https://gitlab-ce.iut.u-bordeaux.fr/rsarrazainpe/s2.03-installation-reseau/-/wikis/MAINPAGE/DOCUMENTATION#6-nextcloud)
* [7/ ONLYOFFICE](https://gitlab-ce.iut.u-bordeaux.fr/rsarrazainpe/s2.03-installation-reseau/-/wikis/MAINPAGE/DOCUMENTATION#7-onlyoffice)
* [8/ NEXTCLOUD PLUGINS](https://gitlab-ce.iut.u-bordeaux.fr/rsarrazainpe/s2.03-installation-reseau/-/wikis/MAINPAGE/DOCUMENTATION#8-nextcloud-plugins)

---

## 1/ NEmu - VIRTUAL ENVIRONMENT

NEmu is an open source virtual environment. It allows to emulate a network to create and interconnect a topology of machines in a software manner, without physical hardware.

#### **1.1/ NEmu LEXICON**

| Term | Definition |
|------|------------|
| **VNet** | The virtual network , and all the network infrastructure simulated by NEmu. |
| **VHost** | The virtual hosts are machines at the end of the network (leaves of the networks). In our project this corresponds to alice, bob, ncloud, office. |
| **VRouter** | The virtual router corresponds machine responsible for interconnecting the subnets. |

In this project, all physical connections between machines are considered as already established by the emulator. You only have to configure the network layer (IP addresses, routes, services , see tutorial ).

> The save of the environment is stored in a `ncloud.tgz` archive. It will be necessary to restore this archive before relaunching the environment to find the previous state.

#### **1.2/ NEmu COMMANDS**

When the environment is launched, the following prompt appears in the main terminal:

`[nemu]~>`

All NEmu commands are executed following this prompt.

**In your terminal :**

> To Launch the virtual network (the router starts automatically) :\
> `/mnt/netta/apps/vnet/nemu-vnet ncloud`
>
> To restore an existing save :\
> `/mnt/netta/apps/vnet/nemu-restore $HOME/vnet/ncloud.tgz`

**In the NEmu terminal `[nemu]~>` :**

> `cli()` Launches client machines: alice and bob\
> `srv()` Launches server machines: ncloud and office

> `StartVNode('name')` To start a single virtual machine\
> `StopVNode('name')` To stop a single virtual machine\
> `RebootVNode('name')` To restart a single virtual machine

> `save()` Save (turn off all machines BEFORE with poweroff!)\
> `quit()` Quit cleanly the NEmu terminal

**In the terminal of each virtual machine :**

> `startx` Go to graphic mode (XFCE desktop)\
> `reboot` Restart the machine\
> `poweroff` Turn off cleanly the machine

#### **1.3/ NeMU TIPS**

| Problem | Solution |
|---------|----------|
| Mouse trapped in a VM | **Ctrl + Alt + G** |
| Blocked numeric keypad | Press **2 times** on **Num Lock** |
| Display too long | **Shift + PageUp** / **Shift + PageDown** |

---

## 2/ NETWORKS

#### **2.1/ NETWORK LEXICON**

| Term | Definition |
|------|------------|
| **Switch** | Its role is to connect machines of a same subnet (here, one switch for the Client Lan and one switch for the Server Lan). |
| **Router** | Its role is to interconnect several different subnets.Here the router has an interface in each network (eth0 and eth1) and serves as a gateway for example so Alice can communicate with Nextcloud. It also manages access to Internet via eth2. |

#### **2.2/ ADRESSING PLAN**

This corresponds to the roadmap of your network. We methodically choosed to assign IP addresses to each equipment in order to find a logic .

We therefore aim to follow the following range 192.168.0.0 /16 for the two subnets of size /24

**What is a /24 network?**

A /24 mask means that the first 3 bytes (the first 24 bits, meaning `255.255.255.0`) define the identity of the network. (3 \* 8 = 24 ) Only the last byte varies to identify machines.We has therefore 254 IP addresses available for machines per subnet.

#### **2.3/ OUR TWO SUBNETS**

| Subnet | Range | Usage |
|--------|-------|-------|
| Lan Server | `192.168.10.0/24` | ncloud, office, router (eth0) |
| Lan Client | `192.168.20.0/24` | alice, bob, router (eth1) |

#### **2.4/ CHOSEN IP ADRESSES**

| Machine | Interface | IP Address |
|---------|-----------|------------|
| router | eth0 | 192.168.10.254 |
| ncloud | eth0 | 192.168.10.1 |
| office | eth0 | 192.168.10.2 |
| router | eth1 | 192.168.20.254 |
| alice | eth0 | 192.168.20.1 |
| bob | eth0 | 192.168.20.2 |

> **Remark :** The router does not have a gateway configured, because it directly knows all subnets via its own interfaces.

#### **2.5/ NETWORK INTERFACES**

An interface and the connection point between the computer and the networks. There can there be one or several interface , this corresponds to the number of networks to which the computer is connected.

![image.png](uploads/89c48676204a08049446e54d3caad61c/image.png){width="576" height="285"}

We can here see in the diagram that each machine at the end of networks only has a single interface ( `eth0` ) , the router it has three interface because it is connected to the two sub networks Lan Server and Lan Client and to internet ( `eth2` on the diagram ). This last one will not be to configure in this project. Also its interface can be turn on or turned off , it will be necessary in the project to turn them on.

**The loopback interface (lo)**

Loopback ( lo ) : It's a virtual interface, internal to the machine, which always has the IP address `127.0.0.1` It serves so that the machine communicates with itself. It serves to test if local network services (like the Nextcloud or OnlyOffice server) work well before opening them to other machines of the network

## 3/ THE SUDO COMMAND

`sudo` allows a standard user to execute an administrator command without however having the rights.

The system consults the file `/etc/sudoers` to check if the user has the right.

> **Add a user to the sudo group :**
>
> `usermod -aG sudo <login>`

> **Verify membership in the sudoer group:**
>
> `id <login>`

## 4/ NETWORK CONFIGURATION

We use the commands `ifconfig` or `ip`

> **List active interfaces**\
> `ifconfig` `ip -br addr`

> **List all interfaces**\
> `ifconfig -a`

> **Assign an IP address to an interface**\
> `ifconfig eth0 192.168.10.1 netmask 255.255.255.0`\
> or\
> `ip addr add 192.168.10.1/24 dev eth0`

> **Turn on an interface**\
> `ifconfig eth0 up`\
> `ip link set eth0 up`

> **Turn off an interface**\
> `ifconfig eth0 down`\
> `ip link set eth0 down`

> **Test connectivity :**\
> `ping 192.168.10.2 `( or other address ) -\> Test the reachability\
> `ssh root@192.168.10.2` -\> SSH connection to a remote machine\
> `traceroute 192.168.10.2` -\> Lists all routers crossed to destination

#### **4.1/ DYNAMIC CONFIGURATION**

Dynamic configuration consists to inject the network parameters into the RAM. This serves to do quick tests and to set up a temporary network. However as soon as the machine is turned off or restart all the network configuration will be lost. If you turn off at this moment **it will therefore be necessary to redo everything next time**.

#### 4.2/ STATIC CONFIGURATION

Static configuration allows to define network parameters on the file `/etc/network/interfaces`. Thus at each boot it is on these network parameters that NEmu is going to itself launch which allows to keep the configuration.

**Description of parameters**

| Directive | Meaning |
|-----------|---------|
| `auto eth0` | Activates the interface automatically at startup |
| `iface eth0 inet static` | Configures the interface in fixed IP (static) |
| `address` | IP address of the machine |
| `netmask` | Subnet mask |
| `gateway` | Default gateway (address of the router ) |

> Remark : The router does not have a gateway because it already knows all the sub networks thanks to interface

#### 4.3/ IP FORWARD

By default, the router rejects packets that are not to it so that the router transmits packets between the two subnets, it is necessary to activate packet forwarding (IP forwarding) : `echo 1 > /proc/sys/net/ipv4/ip_forward`

## 5/ PACKAGE MANAGEMENT

We installation of software under Linux thanks to a package manager.

Its role is to make a simple procedure to install, update or delete software, while automatically managing dependencies ( the other packages necessary for the functioning of a software).

#### 5.1/ APT

`apt` is the package manager used by **Debian** .

| Command | Action |
|---------|--------|
| `sudo apt update` | Update the list of available software |
| `apt search <name>` | Search for a package |
| `apt show <name>` | Display the details of a package |
| `apt list --installed` | List the packages installed on the system |
| `sudo apt install <name>` | Install a package |
| `sudo apt remove <name>` | Delete a package |
| `sudo apt upgrade` | Update all system packages |

#### 5.2/ SNAP

`snap` is a particular package manager that provides a software with all its dependencies in a single package.

**Install snapd via apt :**

`sudo apt install snapd`

| Command | Action |
|---------|--------|
| `snap find <name>` | Search for a snap package |
| `snap info <name>` | Display the details of a package |
| `snap list` | List installed snap packages |
| `snap install <name>` | Install a package |
| `snap remove <name>` | Delete a package |
| `snap refresh` | Update all snap packages |
| `snap restart <name>` | Restart a snap service |

#### 5.3/ MANAGERS ON OTHER SYSTEMS

| System | Manager | Format of packages |
|--------|---------|--------------------|
| Debian / Ubuntu | `apt` | `.deb` |
| Windows | `winget`, `Chocolatey`, `Scoop` | `.exe`, `.msi` |
| macOS | `Homebrew`, `MacPorts` |  |

---

## 6./ NEXTCLOUD

Nextcloud is an open source drive allowing to store, synchronize and share files, in the manner of a Google Drive or Dropbox. It is requested to installed it on the machine `ncloud`.

There is a Nextcloud heavy client (nextcloud-desktop) which is an application installed on alice and bob machines which automatically synchronizes a local folder with the Nextcloud server.

#### 6.1/ INSTALLATION

Nextcloud has many dependencies. Installation via `snap` greatly simplifies this procedure.(see tp) To access the web interface, you must go to graphic mode with `startx`, then open a browser and navigate to the IP address of ncloud in the Lan Server : If the connection was made inadvertently via `127.0.0.1`, correct with :

> `snap set nextcloud listen.http= 192.168.10.1`

> `snap run nextcloud.occ config:system:set trusted_domains 1 --value=192.168.10.1`

> `snap restart nextcloud`

These lines allows to correct the ip address and to restart nextcloud in order to have the new functional version.

#### 6.2/ XFCE

XFCE is a free and open-source desktop environment for Linux operating systems. It's an environment designed to be fast, light and stable, while remaining visually attractive and easy to use as you will be able to see. It allows to have a simple graphic interface to work on nextcloud.

#### 6.3/ MIMETYPES

When we download a file download a file from a server, the server sends the file accompanied by its MIME type.This allows the computer to know what to do with the file . If there is this alert it means that the web server is not yet well configure. It sends files with an unknown MIME type so your computr does not know what to do with it.

**Resolve the alert on mimetypes :**

`snap run nextcloud.occ maintenance:repair --include-expensive`

#### 6.4/ HTTPS SECURITY

By default, Nextcloud uses the HTTP protocol, which does not encrypt data. In an HTTP connection, everything transferred between the client machine and the server, including passwords, and personal files is sent in plain text. To secure connections, you must switch to HTTPS, which makes a secure and encrypted tunnel between the user's browser and the server. Even if someone malicious intercepts the packets, the data will be unreadable to them.

#### 6.5/ THE SSL/TLS PROTOCOL

**SSL/TLS** (Secure Sockets Layer / Transport Layer Security) is an encryption protocol that secures communications on Internet. This allows :

* Confidentiality because exchanged data are encrypted and unreadable.
* Integrity because data cannot be modified in transit.
* Authentication where we make sure of the identity of the server.

> HTTPS corresponds to HTTP + TLS encryption.

#### 6.6/ X.509 CERTIFICATES

An X.509 certificate is a digital document that attests to the identity of a server. It contains :

* The public key of the server.
* Information about the entity (domain name or IP address).
* The signature of a certification authority.

#### 6.7/ CERTIFICATION AUTHORITIES

A certification authority is an organization that guarantees the authenticity of certifica. Browsers include a list of recognized certification authorities (for example: Let's Encrypt, DigiCert, Comodo). When a certificate is recognized, the browser accepts it without alert.

**Self-signed certificates**

A self-signed certificate is a certificate signed by the server itself, and not by a recognized certification authority.Thus the browser displays a security alert because it cannot verify the identity of the server with an external authority.

In this project, we use self-signed certificates , which explains the alert during connection. You must add an exception manually in the browser.

#### 6.8/ MULTI-FACTOR AUTHENTIFICATION (MFA / TOTP)

**MFA / 2FA**

Multi-factor authentication (MFA) strengthens security by asking for several proofs of identity to connect. In its two-factor version it combines , the password and a temporary code generated by an app on your phone.

Thus, even if a password is compromised, an attacker cannot connect without the second factor.

**TOTP (Time-based One-Time Password)**

TOTP is the standard method of 2FA. It generates a 6-digit code valid for about 30 seconds which calculated from a shared secret and the current time. The application on the phone and the server must be synchronized in time.

Common TOTP applications :

* Google Authenticator
* Authy
* Microsoft Authenticator
* FreeOTP

### 6.9/ HAVEIBEENPWNED

haveibeenpwned.com is a free service that lists data leaks on Internet. It allows to verify if an email address has been expose during a known data violation.

Nextcloud integrates an automatic verification against this database during the creation or modification of passwords, to avoid the use of already compromised passwords .

---

## 7/ ONLYOFFICE

OnlyOffice is a document editing service (like LibreOffice for example) functioning directly in the browser. It is installed on the machine `office`.

To not overload the `ncloud` server, OnlyOffice is installed separately then connected to Nextcloud via a plugin.

---

## 8/ NEXTCLOUD PLUGINS

Nextcloud plugins ( or applications) install themselves from the **Applications menu** of the administrator account. They extend the base functionalities of the service.

#### 8.1/ ONLYOFFICE Plugin

Connects Nextcloud to the OnlyOffice service to allow document editing directly in the browser.

#### 8.2/ Splash Plugin

Splash displays a dynamic background image on the Nextcloud login screen. It can connect to image providers like Wallhaven or Bing to automatically renew the background.

#### 8.3/ Passwords Plugin

Password manager integrated into Nextcloud. Allows to create and share passwords between users in a secure manner.

#### **8.4/ Secrets Plugin**

Manager of encrypted secrets which are confidential information like API keys or secret notes.Secrets can be shared via a unique URL with limited use.

#### 8.5/ Diagramming Plugin

Integrates the Draw.io diagram editor directly into Nextcloud.It allows to create and modify diagrams (flowcharts, network diagrams, UML...) from the browser, without additional software.

#### 8.6/ Calendar Plugin

Adds a calendar to Nextcloud. It is possible to create shared calendars between members of a group and to create events from different accounts.

#### 8.7/ FormVox Plugin

Allows to create forms and polls directly in Nextcloud.

---

[**MAIN PAGE** ](https://gitlab-ce.iut.u-bordeaux.fr/rsarrazainpe/s2.03-installation-reseau/-/wikis/MAINPAGE)| [**TUTORIAL**](https://gitlab-ce.iut.u-bordeaux.fr/rsarrazainpe/s2.03-installation-reseau/-/wikis/MAINPAGE/TUTORIAL)