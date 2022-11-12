# Content
[Introduction (Read first)](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#introduction-read-this-one)   
[Direct IP](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#direct-ip)   
[Internet Lobby](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#internet-lobby)   
[Network/LAN](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#networklan)   
[Port forwarding](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#port-forwarding)   
[Firewall](https://github.com/Return-To-The-Roots/s25client/wiki/How-to-host-a-game#firewall)   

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
**IMPORTANT **   
**We do not host your games. Seeing a game in the list doesn't mean you can connect at all. You need to forward a port, which is not possible for everybody! If you have problems hosting, either ask via Discord or try TODO Link!**   
The Internet Lobby allows clients to find and connect to your game fast. You also don't need to know your external IP Address. You need a valid board account at https://www.siedler25.org/ to connect to the lobby. The Username and Password are the same as your board account.   
   
### Add Server   
![](https://i.imgur.com/WIquQQC.png)   
When setting up the server, make sure that the correct Server-Port (Default 3665) is used.  
   
### Connect
Select any server you want to connect to and hit the Connect button. If the game is running or full, you won't be able to join. If the server you are trying to join is password protected, you are asked to enter it.   
   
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
This is also something that most likely prevents you from hosting or joining a game. Depending on your firewall (either your OS or your security software) you have to allow either RttR or port 3665.

PH
