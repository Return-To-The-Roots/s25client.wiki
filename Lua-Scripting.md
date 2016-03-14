# Content:  
[Information](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#information)  
[Events](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#events)  
[Functions](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#functions)  
[GD_*](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#gd_)  
[BLD_*](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#bld_)  
[JOB_*](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#job_)  
[Example](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#example)  
[Videos](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#videos)  

## Information:  
LUA scripts are loaded from pathtomap.lua for a map at pathtomap.swd. The game will look for a file ending in '.lua' instead of '.swd'. Please be aware that case matters for some operating systems. The file will be sent to all clients, overwriting files in the user's own rttr MAPS directory.  
  
[Back](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#content)  
  
## Events:  
**onStart()**  
called at the start of the game, after the headquarters are placed.

**onOccupied(player_id, x, y)**  
called every time a point on the map gets occupied by a player.

**onExplored(player_id, x, y)**  
called every time a point on the map becomes visible for a player.

**onGameFrame(gameframe_number)**  
Gets called every game frame.

**onResourceFound(player_id, x, y, type, quantity)**  
Given resource (0=iron, 1=gold, 2=coal, 3=granite, 4=water) was found at x,y.  
  
[Back](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#content)  
  
## Functions:
**rttr.AddWares(player, type, amount, ...)**  
Add the specified goods to the player's first warehouse. 'type' and 'amount' may be repeated, but have to appear in pairs.

**rttr.AddPeople(player, type, amount, ...)**  
Add the specified people to the player's first warehouse. 'type' and 'amount' may be repeated, but have to appear in pairs.

**rttr.EnableBuilding(player, type, ...)**  
Enable the buildings specified after player. 'type' may be repeated to enable multiple buildings.
With no type given, all buildings are enabled.

**rttr.DisableBuilding(player, type, ...)**  
Disable the buildings specified after player. 'type' may be repeated to disable multiple buildings.
With no type given, all buildings are disabled.

**rttr.SetRestrictedArea(player, x1,y1, ...)**  
This restricts the area a player may have territory in. If called without any x/y-values, the restrictions are lifted. Otherwise, the coordinates specify one or multiple polygons the player may have territory in. A polygon inside a polygon will create a hole in it. To specify multiple polygons, start with a 0,0-pair followed by the first polygon, another 0,0-pair, the second polygon etc. and a final 0,0-pair at the end. For multiple polygons, each polygons first point has to be repeated at the end of it.

**rttr.GetGF()**  
Returns the current game frame number.

**rttr.AddStaticObject(x, y, id, file = 0xFFFF, size = 0)**  
Adds new static object. Only environment/static objects and empty space can be overwritten.
id: id in file
file: 0xFFFF map_?_z.lst, 0-5 mis?bobs.lst
size: 0 for hut, 1 for house, 2 for castle.
See [GameWorld.cpp](http://bazaar.launchpad.net/~flosoft/s25rttr/trunk/view/head:/src/GameWorld.cpp#L264)

**rttr.AddEnvObject(x, y, id, file = 0xFFFF)**  
Adds new environment object. Only environment/static objects and empty space can be overwritten.
id: id in file
file: 0xFFFF map_?_z.lst, 0-5 mis?bobs.lst
See [GameWorld.cpp](http://bazaar.launchpad.net/~flosoft/s25rttr/trunk/view/head:/src/GameWorld.cpp#L264)

**rttr.Chat(player, message...)**  
Sends message to player (-1 for all players).

**rttr.Log(message...)**  
Log to console.

**rttr.PostMessage(player, message...)**  
Send post message to player.

**rttr.PostMessageWithLocation(player, x, y, message...)**  
Send post message to player (with location x, y).

**rttr.PostNewBuildings(player, building_type...)**  
Inform player that he can now build building_type.

**rttr.GetPlayerCount()**  
Returns number of players.

**rttr.GetPeopleCount(player, job_type)**  
Get number of people a player has with a given job.

**rttr.GetWareCount(player, ware_type)**  
Get number of wares a player has of a given type.

**rttr.GetBuildingCount(player, building_type)**  
Get number of buildings a player has of a given type.

**rttr.MissionStatement(player, title, message...)**  
Send mission statement to player:
rttr.MissionStatement(0, "Diary", "Forth day\n\n\nThere are ", rttr.GetBuildingCount(0, BLD_WELL), " wells now.")

**rttr.AIConstructionOrder(player,x,y,buildingtype)**  
orders ai to build buildingtype at the given x,y location (ai will usually retry at a nearby location if the location is bad)  
  
**rttr.ModifyPlayerHQ(player, isTent)**  
Sets whether the players HQ is shown as a tent (1) or not (0)

[Back](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#content)  
  
## GD_*:  
0 = GD_BEER  
1 = GD_TONGS  
2 = GD_HAMMER   
3 = GD_AXE  
4 = GD_SAW  
5 = GD_PICKAXE  
6 = GD_SHOVEL  
7 = GD_CRUCIBLE  
8 = GD_RODANDLINE  
9 = GD_SCYTHE  
10 = GD_WATEREMPTY  
11 = GD_WATER  
12 = GD_CLEAVER  
13 = GD_ROLLINGPIN  
14 = GD_BOW  
15 = GD_BOAT  
16 = GD_SWORD  
17 = GD_IRON  
18 = GD_FLOUR  
19 = GD_FISH  
20 = GD_BREAD  
21 = GD_SHIELDROMANS  
22 = GD_WOOD  
23 = GD_BOARDS  
24 = GD_STONES  
25 = GD_SHIELDVIKINGS  
26 = GD_SHIELDAFRICANS  
27 = GD_GRAIN  
28 = GD_COINS  
29 = GD_GOLD  
30 = GD_IRONORE  
31 = GD_COAL  
32 = GD_MEAT  
33 = GD_HAM  
34 = GD_SHIELDJAPANESE  
35 = GD_NOTHING  
  
[Back](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#content)  
  
## BLD_*:  
0 = BLD_HEADQUARTERS  
1 = BLD_BARRACKS       
2 = BLD_GUARDHOUSE    
3 = BLD_NOTHING2       
4 = BLD_WATCHTOWER     
5 = BLD_NOTHING3       
6 = BLD_NOTHING4       
7 = BLD_NOTHING5       
8 = BLD_NOTHING6       
9 = BLD_FORTRESS       
10 = BLD_GRANITEMINE     
11 = BLD_COALMINE       
12 = BLD_IRONMINE       
13 = BLD_GOLDMINE       
14 = BLD_LOOKOUTTOWER    
15 = BLD_NOTHING7       
16 = BLD_CATAPULT      
17 = BLD_WOODCUTTER     
18 = BLD_FISHERY        
19 = BLD_QUARRY         
20 = BLD_FORESTER       
21 = BLD_SLAUGHTERHOUSE  
22 = BLD_HUNTER         
23 = BLD_BREWERY        
24 = BLD_ARMORY         
25 = BLD_METALWORKS    
26 = BLD_IRONSMELTER   
27 = BLD_CHARBURNER     
28 = BLD_PIGFARM        
29 = BLD_STOREHOUSE     
30 = BLD_NOTHING9       
31 = BLD_MILL           
32 = BLD_BAKERY         
33 = BLD_SAWMILL       
34 = BLD_MINT          
35 = BLD_WELL           
36 = BLD_SHIPYARD      
37 = BLD_FARM          
38 = BLD_DONKEYBREEDER  
39 = BLD_HARBORBUILDING  
40 = BLD_NOTHING  
  
[Back](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#content)  
  
## JOB_*:  
0 = JOB_HELPER            
1 = JOB_WOODCUTTER        
2 = JOB_FISHER            
3 = JOB_FORESTER          
4 = JOB_CARPENTER         
5 = JOB_STONEMASON        
6 = JOB_HUNTER            
7 = JOB_FARMER            
8 = JOB_MILLER            
9 = JOB_BAKER             
10 = JOB_BUTCHER           
11 = JOB_MINER             
12 = JOB_BREWER            
13 = JOB_PIGBREEDER        
14 = JOB_DONKEYBREEDER     
15 = JOB_IRONFOUNDER       
16 = JOB_MINTER            
17 = JOB_METALWORKER       
18 = JOB_ARMORER           
19 = JOB_BUILDER           
20 = JOB_PLANER            
21 = JOB_PRIVATE           
22 = JOB_PRIVATEFIRSTCLASS  
23 = JOB_SERGEANT          
24 = JOB_OFFICER           
25 = JOB_GENERAL           
26 = JOB_GEOLOGIST         
27 = JOB_SHIPWRIGHT        
28 = JOB_SCOUT             
29 = JOB_PACKDONKEY        
30 = JOB_BOATCARRIER       
31 = JOB_CHARBURNER        
32 = JOB_NOTHING   
  
[Back](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#content)  
  
##Example:
    -- start callback, called after everything is set up  
    function onStart()  
        -- add 100 generals and 10 officers for player 0  
        rttr.AddPeople(0, JOB_GENERAL, 100, JOB_OFFICER, 10)  
    end  
      
    function onGameFrame(no)
        -- every 100 gf...
        if no % 100 == 0 then
            -- for all players..
            for player = 0, rttr.GetPlayerCount() - 1 do
                rttr.Chat(0xFFFFFFFF, "[Player ", player, " @GF ", rttr.GetGF() , "] helpers: ", rttr.GetPeopleCount(player, JOB_HELPER), ", wells: ", rttr.GetBuildingCount(player, BLD_WELL), ", water: ", rttr.GetWareCount(player, GD_WATER))
            end
        end
    end
    
    -- just output a message for now
    function onOccupied(player, x, y)
        rttr.Log("Point occupied: ", player, ": ", x, ",", y)
    end
    
    -- just output a message for now
    function onExplored(player, x, y)
        rttr.Log("Point explored: ", player, ": ", x, ",", y)
    end
    
    -- disable barracks (building 1) for player 0
    rttr.DisableBuilding(0, BLD_BARRACKS)

    -- restrictions for player 0
    rttr.SetRestrictedArea(0, 0,42, 255,42, 255,255, 0,255)
  
[Back](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#content)  
  
## Videos:  
[1 - Quickstart](https://www.youtube.com/watch?v=Oc7gDT2zK0A&list=PLRJTCO4nl4r8AFwfmHlAQSUlpF6CUP0Ca&index=1)  
[2 - Functions](https://www.youtube.com/watch?v=fUlJ2ax9rhU&index=2&list=PLRJTCO4nl4r8AFwfmHlAQSUlpF6CUP0Ca)  
[3 - Sending a message](https://www.youtube.com/watch?v=mUSvPdk9ecI&list=PLRJTCO4nl4r8AFwfmHlAQSUlpF6CUP0Ca&index=3)  
[4 - Enable or Disable Buildings](https://www.youtube.com/watch?v=SFv0TqE5NWo&index=4&list=PLRJTCO4nl4r8AFwfmHlAQSUlpF6CUP0Ca)  
[5 - Counting and adding wares or people](https://www.youtube.com/watch?v=TJo8pGvfFY8&index=5&list=PLRJTCO4nl4r8AFwfmHlAQSUlpF6CUP0Ca)  
[6 - Custom objects](https://www.youtube.com/watch?v=Rj1iYdSP6yY&list=PLRJTCO4nl4r8AFwfmHlAQSUlpF6CUP0Ca&index=6)  
[Custom animated Objects](https://www.youtube.com/watch?v=7JSHuJ36Jtk&list=PLRJTCO4nl4r8AFwfmHlAQSUlpF6CUP0Ca&index=7)  
[Neutral Tribes Tests](https://www.youtube.com/watch?v=TE9_To1Bl0I)  
  
[Back](https://github.com/Return-To-The-Roots/s25client/wiki/Lua-Scripting#content)  
  