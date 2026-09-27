**S2.03 - NETWORK INSTALLATION**

**Rafael PEETERS & Antonin CARPENTIER**

June 2026

# INSTALLING A NEXTCLOUD ENVIRONMENT - TUTORIAL

[**MAIN PAGE**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki) | [**DOCUMENTATION**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION)

---

This tutorial details how to set up a complete and secure [**Nextcloud**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#6-nextcloud) infrastructure, starting from basic network routing all the way to application deployment and client synchronization.

---

## SUMMARY

* [1/ LAUNCHING THE VIRTUAL MACHINE](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/TUTORIAL#1-launching-the-virtual-machine)
* [2/ POWERING THE VIRTUAL MACHINE OFF](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/TUTORIAL#2-powering-the-virtual-machine-off)
* [3/ CONFIGURING THE MACHINES](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/TUTORIAL#3-configuring-the-machines)
* [4/ INSTALLING NEXTCLOUD](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/TUTORIAL#4-installing-nextcloud)
* [5/ NEXTCLOUD SECURITY](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/TUTORIAL#5-nextcloud-security)
* [6/ NEXTCLOUD GENERAL CONFIGURATION](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/TUTORIAL#6-nextcloud-general-configuration)
* [7/ INSTALLING ONLYOFFICE](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/TUTORIAL#7-installing-onlyoffice)
* [8/ NEXTCLOUD PLUGINS](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/TUTORIAL#8-nextcloud-plugins)
* [9/ INSTALLING THE DESKTOP CLIENT](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/TUTORIAL#9-installing-the-desktop-client)

---

## 1/ LAUNCHING THE VIRTUAL MACHINE

#### **1.1/ IN THE REGULAR TERMINAL**

To get started, we first need to access the virtual machine.

> To restore your previously made changes, type this following command in your terminal :
>
> `/mnt/netta/apps/vnet/nemu-restore $HOME/vnet/ncloud.tgz`

> Then, type this to start the virtual machine :
>
> `/mnt/netta/apps/vnet/nemu-vnet ncloud`

The virtual machine should launch, and your terminal should turn into the [**NEmu**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#1-nemu---virtual-environment) terminal.

#### **1.2/ IN THE NEMU TERMINAL**

Now, you need to start the bob and alice machines.

> To do this, simply type `cli()` in the terminal.

#### **1.3/ ON THE VIRTUAL MACHINE**

You can now connect to either bob or alice (let's say alice), using root as a login, and plop as a password.

> * To add a new user, type this in the terminal : `adduser alice`
> * Then, type this to give [sudo](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#3-the-sudo-command) rights to alice : `usermod -aG sudo alice`
> * Finally, you can check that alice is part of the sudo group : `id alice`

This is what should show up on your terminal -\>

![image.png](uploads/4d574066e0c0c6534323d3ec8fc357ae/image.png)

> You can now log back in with alice by writing `exit` in the terminal.

The terminal should then look like this afterwards -\>

![image.png](uploads/12665931c126b1052982e72b9801e84d/image.png)

_To use sudo commands when logged in like this, you must type `sudo` first, every time._

> **You can now do the same manipulations for bob.**

---

## 2/ POWERING THE VIRTUAL MACHINE OFF

Type `poweroff` in all the virtual machines that are powered on.

Then, on the **NEmu** terminal, type `save()`, wait for the save to be over, and then type `quit()`, like below -\>

![image.png](uploads/3ffb3ac7b8b823d543eeefef10220e9e/image.png)

This should bring you back to the regular terminal.

---

## 3/ CONFIGURING THE MACHINES

We will now assign IP addresses and set up the routing rules so that all of our virtual machines can communicate with each other.

---

_From now on, all commands will be typed in the virtual machine._

You can choose between a [**dynamic**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#41-dynamic-configuration) or [**static**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#42-static-configuration) configuration. Keep in mind that dynamic settings are temporary and will be lost after a reboot, whereas static configurations are permanent.

Here is an example of an IP address configuration -\>

![image.png](uploads/caae965f5ce7296718797a3c60487603/image.png)

More about networks [**here**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#2-networks)**.**

#### **3.1/ DYNAMIC CONFIGURATION**

> To dynamically configure the machines, you need to type the following command :
>
> `ifconfig <iface> <@IP> netmask 255.255.255.0`

> To check if it worked, use this command : `ifconfig -a`

You should do it on every machine, twice on the router. Here is how it should look on the router -\>

![image.png](uploads/28b6cfedeee65eec82fdfe399edff45a/image.png)

> To truly check if it worked, use the `ping <destination>` command to send packages to another machine.

The ping should now work as of right now, giving you this error -\>

![image.png](uploads/16b4752e953f20c59e4899c8a9516609/image.png)

> That is because we still need to tell router that he should transmit the packages not meant for it, using this command: `echo 1 > /proc/sys/net/ipv4/ip_forward`

> Finally, we need to tell bob, alice, ncloud and office that router must be their gateway, with this command:
>
> `route add default gw <@GATEWAY IP>`

The ping should now work, as you can see below -\>

![image.png](uploads/15497a220b0b8bbca82375073066653e/image.png)

> You can type the command `traceroute <destination>` to check which routers are used by your packets to reach the destination.

If you are content with the [**dynamic**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#41-dynamic-configuration) configuration, skip the [static](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#42-static-configuration) configuration and move on to the rest of the tutorial. Just note that if you power the machines down, the configuration will not be saved.

If you want to move on to static, type `reboot` in the terminal and move on to the next part.

#### **3.2/ STATIC CONFIGURATION**

> To statically configure the machines, you need to edit the file `/etc/network/interfaces` on each machine.
>
> You can use `nano` to edit the file: `nano /etc/network/interfaces`

For every machine, add this block of code :

```
auto <iface>
iface <iface> inet static
    adress <@IP> 
    netmask 255.255.255.0 
    gateway <@GATEWAY IP>
```

The final file should look like this for alice.

![image.png](uploads/3a0cbfffa4edb39b767c1263c2de1cc0/image.png)

_Note that you need to add both interfaces for the router, eth0 and eth1, but that it does not need a gateway._

> You also need to add this command at the end of the router's file to allow package transfer :
>
> `up echo 1 > /proc/sys/net/ipv4/ip_forward`

_To save type ctrl+O and enter, and type ctrl+X and enter to quit._

> Once the file is saved, apply the configuration with :
>
> `systemctl restart networking`

It should work if the terminal looks like this -\>

![image.png](uploads/57fd9e97b1b4c956beeb8ddfe287fb37/image.png)

> If something goes wrong, you can check the logs using :
>
> * `systemctl status networking`
> * `journalctl --reverse --unit networking`

> Test everything again with `ping` or a `traceroute` between all machines.

The network configuration is now operational, and this time the config will survive a reboot.

---

## 4/ INSTALLING NEXTCLOUD

Now, we will install the core [**Nextcloud**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#6-nextcloud) application on our server using **Snap**.

---

_All actions in this section happen on the ncloud machine._

#### **4.1/ INSTALLING SNAP**

Nextcloud has a lot of dependencies, so we use [**snap**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#52-snap) to make our life easier. Snap bundles the app and all its dependencies in one package.

> Install snap with apt, with :
>
> * `apt update`
> * `apt install snapd`
> * `snap install core`

#### **4.2/ INSTALLING NEXTCLOUD**

> Now install Nextcloud itself, with :
>
> `snap install nextcloud`

This will take a minute or two.

#### **4.3/ ACCESSING THE WEB INTERFACE**

To finish the install, we will need a browser.

> Start the graphical environment using `startx`

You should now be on the [**XFCE**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#62-xfce) desktop.

> Open a browser and go to `http://192.168.10.1` -\>

![image.png](uploads/ac16e067dc717f46c503e6ceba449e1e/image.png)

> Choose a username and password for the admin account. On first login, do not install the recommended apps, because we want a clean and minimal install.

---

## 5/ NEXTCLOUD SECURITY

We will now secure our server by fixing system warnings, encrypting our web traffic with HTTPS, and setting up two-factor authentication(2FA).

---

Go to the admin settings. You should see a few security warnings.

#### **5.1/ FIXING THE MIMETYPES WARNING**

> Run this command on the ncloud terminal :
>
> `snap run nextcloud.occ maintenance:repair --include-expensive`

More about mimetypes [**here.**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#63-mimetypes)

#### **5.2/ SWITCHING TO HTTPS**

Right now, all our communication is in plain **HTTP**, and anyone on the network could read everything.

We need to switch to [**HTTPS**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#64-https-security), which encrypts the traffic using [**SSL/TLS**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#65-the-ssltls-protocol)**.**

> First, we generate a TLS certificate :
>
> * `cd /var/snap/nextcloud/common/`
> * `certgen -common-name <ncloud_ip> -host <ncloud_ip>`
>
> Then activate HTTPS for Nextcloud :
>
> `snap run nextcloud.enable-https custom -s public.crt private.key public.crt`

This is what your terminal should show -\>

![image.png](uploads/9190b6d1f800ffbe771a3855ff97132f/image.png)

> Reconnect to Nextcloud via `https://192.168.10.1`
>
> Your browser will show a warning, so you need to add an exception -\>

![image.png](uploads/0c8899c51341f7cf0ada9d5c020d206d/image.png)

#### **5.3/ ENABLING TWO-FACTOR AUTHENTICATION (2FA)**

We're going to use [**TOTP**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#68-multi-factor-authentification-mfa--totp) : a 6-digit code that changes every 30 seconds, generated from a secret shared between the server and your phone.

> Install a TOTP app on your phone (Google Authenticator, Aegis or FreeOTP for example).

Then, in [**Nextcloud**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#6-nextcloud) :

> * Go to Apps -\> enable Two-Factor TOTP Provider
> * Go to your account -\> Security -\> activate TOTP
> * Scan the QR code with your phone app
> * Enter the code to confirm -\>

![image.png](uploads/35bf7f8f3fd916d35f62fd5a2b8ebaa1/image.png)

_Don't forget to generate the backup codes in case you lose your phone._

---

## 6/ NEXTCLOUD GENERAL CONFIGURATION

We will now set up the basic rules for our server, create user accounts, and manage sharing permissions.

---

#### **6.1/ SHARING & PASSWORD POLICY**

In Administration settings -\> Sharing :

> Enable public share links, but only with a password -\>

![image.png](uploads/95701a9d37b71a3a146fceeb1509aad4/image.png)

In Administration settings -\> Security :

> - Enforce password policy : lowercase + uppercase + digit
> - Enable verification against the [**haveibeenpwned**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#69-haveibeenpwned) database -\>

![image.png](uploads/5dbcea5f00e6237fa7fc8e20810cad08/image.png)

#### **6.2/ USERS & GROUPS**

> Create the following :
>
> - A group named IUT
> - User alice -\> admin of the IUT group, 5 GB quota, no email
> - User bob -\> no admin rights, 1 GB quota, no email -\>

![image.png](uploads/53f6e3ac184a19a85fe153a5c57917b2/image.png)

> Log out and log back in as alice, then as bob, and personalize their display name and profile picture -\>

![image.png](uploads/8732ed67cc99a9931fcb23d8847f9d89/image.png)

Here's a preview of the IUT group -\>

![image.png](uploads/03b6cd156cf3aca4d42fa44aa8890baa/image.png)

#### **6.3/ SHARED FOLDERS**

> From alice's account :
>
> - Create a folder shared with the IUT group (read + write). Open it from bob's account and create a file there, alice should see it.
> - Generate a password-protected public share link to a random file. Open it in a private window without being logged in to check it works -\>

![image.png](uploads/5393de12cb3ca3c1c3881bf5f856d95d/image.png)

#### **6.4/ DOCUMENT ISSUE**

> Try to open a `.docx` or `.odt` file from the web interface

Nothing happens, because NextCloud doesn't have an editor by default.

That's where OnlyOffice comes in.

---

## 7/ INSTALLING ONLYOFFICE

From now on, we will set up a dedicated [**OnlyOffice**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#7-onlyoffice) server so users can edit text documents directly from their browser.

---

_All actions in this section happen on the office machine._

#### **7.1/ INSTALLATION**

> Install snap with apt, with :
>
> `apt update` `apt install snapd` `snap install core`

> Then, install OnlyOffice via snap :
>
> `snap install onlyoffice-ds`

> Then get the JWT secret _(remember to write it down)_ :
>
> `snap get onlyoffice-ds onlyoffice.jwt-secret`

> And allow remote editing :
>
> `snap set onlyoffice-ds onlyoffice.use-unautorized-storage=true`

This is how your terminal should look -\>

![image.png](uploads/9d523eea77f204464d405d007c1ce929/image.png)

> Test by opening `http://192.168.10.2` in a browser. You should see the OnlyOffice welcome page -\>

![image.png](uploads/2d89572f69c34763372c750eace7a89a/image.png)
#### **7.2/ HTTPS FOR ONLYOFFICE**

Just like for Nextcloud, we need to encrypt the traffic between the two services.

> Generate the certificate
>
> * `cd /var/snap/onlyoffice-ds/current/var/www/onlyoffice/Data/certs/`
> * `certgen -common-name 192.168.10.2 -host 192.168.10.2`
> * `ln -s private.key onlyoffice.key`
> * `ln -s public.crt onlyoffice.crt`

> Then restart the service to activate HTTPS:
>
> `snap restart onlyoffice-ds`

![image.png](uploads/0cd05821fcfda6c77103f79dc4ad169c/image.png)

Reconnect via `https://192.168.10.2` and add the security exception in your browser.

---

## 8/ NEXTCLOUD PLUGINS

We will now expand [**Nextcloud**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#6-nextcloud)'s functionality by installing various extensions from the official app store.

---

_All actions in this section happen on the ncloud browser page._

> To install a plugin: top-right menu -\> Apps -\> search and install.

_All apps are accessible from the top navigation bar._

#### **8.1/ ONLYOFFICE PLUGIN**

> Install the [**ONLYOFFICE**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#81-onlyoffice-plugin) plugin, then go to Administration settings → ONLYOFFICE and configure:
>
> - Server address: `https://<office_ip>`
> - Disable certificate verification (because it's self-signed)
> - Secret key: `<your jwt-secret>`
> - Enable for these extensions: `doc, docx, ppt, pptx, xls, xlsx, odp, ods, odt`

![image.png](uploads/c3631f89c6d1daf8eaf032c55edae290/image.png)

![image.png](uploads/e33f539170903ec5f8c5bfd6d4fd79c0/image.png)

You can now open files with alice or bob (not the admin account).

> Open a `.docx` file from one of the user accounts. It should open directly in the browser with a full editor.

#### **8.2/ SPLASH**

> Install [**Splash**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#82-splash-plugin).
>
> In personalization settings, set Wallhaven or Bing as the image provider -\>

![image.png](uploads/aba47d6335501f3e5de1dd1bc092b88c/image.png)

Log out and check the login screen, it should have a nice background now -\>

![image.png](uploads/62c18c7956ca100e8901b6e49d4e81b2/image.png)

#### **8.3/ PASSWORDS**

> Install [**Passwords**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#83-passwords-plugin).
>
> Create a few passwords from the admin's account and share some with bob or alice -\>

![image.png](uploads/f9bc084967975bfe14354c0397015e84/image.png)

![image.png](uploads/26d5a2769e3db987e06666bf8c9e0aa8/image.png)

#### **8.4/ SECRETS**

> Install [**Secrets**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#84-secrets-plugin).
>
> Create a secret, generate a one-time share URL, and try opening it in a private window.

![image.png](uploads/1b8b258da253c747a3138821b6ef7937/image.png)

![image.png](uploads/08fe70a97d2c2809562c83ba19b59f13/image.png)

#### **8.5/ DIAGRAMMING**

> Install [**Diagramming**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#85-diagramming-plugin)
>
> Create a quick diagram from the web interface to test it -\>

_You can make new diagrams from the folder app._

![image.png](uploads/3b71ef221f8d107a7ee9e38ae5508284/image.png)

#### **8.6/ CALENDAR**

> Install [**Calendar**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#86-calendar-plugin).
>
> Create a shared calendar for the **IUT** group -\>

![image.png](uploads/ed1314b81f2440546d98c6500af1edc1/image.png)

![image.png](uploads/f28f66443c33fc96165994bd9b333ac7/image.png)

_You can add events from both alice and bob to make sure sharing works._

#### **8.7/ FORMVOX**

> Install [**FormVox**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#87-formvox-plugin).
>
> Create a simple form or poll, share it, and answer it -\>

![image.png](uploads/822f7c078071012b5b5c97520308363b/image.png)

![image.png](uploads/fb9f94b664e486ab79ca208923356d3e/image.png)

![image.png](uploads/efd37bd4ebc9431358312960fb7ca90a/image.png)

#### **8.8/ EXTRA PLUGINS**

You are not limited to the plugins that we showed above, as there are hundreds of plugins available on **Nextcloud**. We installed two more of our choice, but you are free to install as many as you like.

We chose to install Notes, for quick markdown notes synced across other accounts -\>

![image.png](uploads/4646c279192e5e38186ca8900b71d3a0/image.png)

As well as DOOM, to have some fun after this long and tiring configuration -\>

![image.png](uploads/2709405624e583e38fa724fbf52c2b1c/image.png)

---

## 9/ INSTALLING THE DESKTOP CLIENT

_All actions in this section happen on the alice and bob machines, with their respective user accounts._

We want files to sync automatically between the server and the client machines.

For that, we install the heavy desktop client.

> Install the Nextcloud desktop client from the terminal :
>
> `apt install nextcloud-desktop`

> If apt doesn't work, you can also grab the AppImage from https://nextcloud.com/install/

Launch it from the [**XFCE**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#87-formvox-plugin) desktop, or type `nextcloud` in a terminal -\>

![image.png](uploads/6b0fc3d428ceb678d90658959425de0a/image.png)

> * Then, enter the server URL: `https://192.168.10.1`
> * Accept the self-signed certificate warning

![image.png](uploads/eee4956e07156650dcfec7b50360a9f1/image.png)

The client will automatically open a page in the web browser asking for permission to link the application.

> * Log in with alice (on alice's machine) or bob (on bob's machine)
> * Choose a local folder to sync (we used `~/Nextcloud`)

![image.png](uploads/fc38d29e004d9bcd3a5cf359c74fd7df/image.png)

In the app, you should get a message that everything is synchronized -\>

![image.png](uploads/858325cbeeeb6cf50f40d7e1bf03dd3c/image.png)

> Test that it is working properly by accessing and creating files from the web interface, and then directly from the shared folder on the client machines.

Congrats if you made it this far! The [**Nextcloud**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION#6-nextcloud) environment should now be operationnal.

You now have a fully working, self-hosted cloud storage and collaboration platform.

Thank you for following this guide!

---

[**MAIN PAGE**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki) | [**DOCUMENTATION**](https://github.com/rafaelpeeters33/Network-Services-Deployment-Wiki/wiki/DOCUMENTATION)