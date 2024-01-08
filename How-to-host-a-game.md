# Content
[Introduction (Read first)](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#introduction-read-this-one)   
[Direct IP](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#direct-ip)   
[Internet Lobby](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#internet-lobby)   
[Network/LAN](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#networklan)   
[Port forwarding](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#port-forwarding)   
[Firewall](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#firewall)   
[VPN Tools](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#vpn-tools)   

# Introduction (Read this one)  
Hosting a game as fairly easy as the RttR-Client has a built in Server. There are three options for hosting a game:   
* [Direct IP](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#direct-ip)
* [Internet Lobby](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#internet-lobby)
* [Network/LAN](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#networklan)
   
In most cases using the [Internet Lobby](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#internet-lobby) is the best choice. However, if the Internet Lobby is currently unreachable or you/your friends don't have/want a board account, you can always use [Direct IP](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#direct-ip). When in the same [Network/LAN](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#networklan) you should go with that option.   
   
**If you are the host, you have to make sure that:**
* The [port you used is forwarded](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#port-forwarding) (Not required when using [Network/LAN](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#networklan))
* Your [firewall](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#firewall) isn't blocking
   
**If you are a client, you have to make sure that:**
* Your [firewall](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#firewall) isn't blocking
   
Still problems hosting or joining a game? Feel free to ask on [Discord](https://discord.gg/kyTQsSx)   
   
# Direct IP
Event if the Internet Lobby is currently unreachable, you can always host Direct IP games. This means that you have to tell everybody who wants to join your external IP. If you have no idea how to find your IP, there are several webservices which can tell you (e.g. https://www.whatsmyip.org/)   
   
### Create Game   
![](https://i.imgur.com/WIquQQC.png)   
When setting up the server, make sure that the correct Server-Port (Default 3665) is used.  
   
### Join Game   
![](https://i.imgur.com/DFiqnsv.png)   
When connecting to a game, make sure you entered the correct IP Address of Host and Server-Port. Both are provided by the hosting player.

# Internet Lobby   
The Internet Lobby allows clients to find and connect to your game fast. You also don't need to know your external IP Address. You need a valid board account at https://www.siedler25.org/ to connect to the lobby. The Username and Password are the same as your board account.   
   
### Add Server   
![](https://i.imgur.com/WIquQQC.png)   
When setting up the server, make sure that the correct Server-Port (Default 3665) is used.  
   
### Connect
Select any server you want to connect to and hit the Connect button. If the game is running or full, you won't be able to join. If the server you are trying to join is password protected, you are asked to enter it.   
   
**IMPORTANT: We do not host your games. Seeing a game in the list doesn't mean you can connect at all. You need to [forward a port](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#port-forwarding), which is not possible for everybody! If you have problems hosting, either ask via [Discord](https://discord.gg/kyTQsSx) or try [VPN Tools](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#zero-tier-one)!**   
   
# Network/LAN   
When you are in the same Network as your friends you can use the Network/LAN feature. This allows you to quickly host and find games in your network without needing an internet connection or a board account.
   
### Add Server   
![](https://i.imgur.com/WIquQQC.png)   
When setting up the server, make sure that the correct Server-Port (Default 3665) is used.  
   
### Connect
Select any server you want to connect to and hit the Connect button. If the game is running or full, you won't be able to join. If the server you are trying to join is password protected, you are asked to enter it.   
   

# Port forwarding   
This is what most likely prevents you from hosting a game. For more information about what Port forwarding is you may read the [Wikipedia](https://en.wikipedia.org/wiki/Port_forwarding) or any other website. This is **not** RttR specific.   
   
**You should forward Port 3665 (Default, you can use any other) TCP.**
   
Depending on your router the actions needed in order to forward a port are different. Sadly we can not provide detailed information on "how do I forward a port" for your specific router. Luckily the internet is a good source for guides and manuals on forwarding a port using your hardware. Simply search for "Port forwarding <YourRouter>" and I'm pretty sure you will find what you need.   
I will try to collect links on most routers used here.
* [Various Routers](https://portforward.com/router.htm)
* [Fritzbox](https://avm.de/service/fritzbox/fritzbox-7590/wissensdatenbank/publication/show/893_Statische-Portfreigaben-einrichten/) (German)
* [Zyxel](https://forum.utorrent.cz/viewtopic.php?t=2848&sid=05d6ee2d020e58989941458124a654f5) (Czech, turn on SIP and ALG)
* [ZTE](https://portforward.com/zte/mf286/) (English)
   
### Testing your forwarding
There are several webservices which can test your ports. Do the following:
1. Host a game in RttR ([Direct IP](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#direct-ip) or [Internet Lobby](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#internet-lobby))
2. Visit any Webservice (e.g. https://www.yougetsignal.com/tools/open-ports/)
3. Enter the port you opened (Default 3665)
4. Hit Check
   
![](https://i.imgur.com/7mfTmoA.png)   
This is what it should look like.   
   
![](https://i.imgur.com/Zsz38MP.png)  
If you see this, your port is not open and clients wont be (likely) able to join. This can be caused by:
* You are currently not hosting a game
* You entered the wrong port when checking
* You entered the wrong port when forwarding
* You forwarded for the wrong machine
* Your [Firewall](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#firewall)   is blocking
   
# Firewall
This is also something that most likely prevents you from hosting or joining a game. Depending on your firewall (either your OS or your security software) you have to allow either RttR or port 3665. You can also use any other port but have to tell every connecting client which port they should use.
   
# VPN Tools
Sometimes it is not possible to forward a port correctly. There are various tools for creating a virtual network, for example [Hamachi](https://www.vpn.net/), [Gameranger](https://www.gameranger.com/) or [Zero Tier One](https://www.zerotier.com). We can not provide such tool. Following there is a description on how to play using [Zero Tier One](https://www.zerotier.com), this is just a personal preference.   
   
## Zero Tier One
### Step 1: Download and Installation
Head over to their [Download Page](https://www.zerotier.com/download/) and download the client. If you are prompted to create an account to create a network, either ignore it since there is an open network or create an account and create your own network. Creating a network is not part of this artice.
   
### Step 2: Launch Zero Tier One   
You have to launch the application if not already running. On windows for example, simply type "Zero" in the search bar. After the app is running, you should see a small icon in the task bar: ![grafik](https://user-images.githubusercontent.com/1276342/201466497-723f8c7c-ccc2-4d36-84ab-2952cdefe7d3.png)
   
### Step 3: Join Network   
You can join any network. For joining a network you need to right click on the task bar icon (see [Step 2](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#step-2-launch-zero-tier-one)). In the context menu you have to select join new network:   
![grafik](https://user-images.githubusercontent.com/1276342/201466595-24f15855-9b93-43ee-9ee6-dab8021ee5d9.png)   
A new window appears:   
![grafik](https://user-images.githubusercontent.com/1276342/201466624-b7ae8f2d-e65d-4610-a747-1c7a87eaa8fc.png)   
Enter either your own ID or use this: ```632ea29085c7fee5```   
    
**IMPORTANT: Everbody needs to be in the same network in order to play together!**    
   
### Step 4: Playing together   
You can now play using [Direct IP](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#direct-ip). Everbody needs to know the hosts' adress. To find that adress, you have to right click on the Zero Tier One app icon (see [Step 2](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#step-2-launch-zero-tier-one)) and select the corresponding network and hover over _Managed Adresses_:   
![grafik](https://user-images.githubusercontent.com/1276342/201466764-9ad1133e-d285-447b-a06d-714c2b65ad68.png)
   
### Important Notes   
* The provided network is a public network
* You should not share files and folders in that network
* You should not devices in that network
* You will be kicked after not connecting for 30 days (thats what Zero Tier One does)
* You can always rejoin