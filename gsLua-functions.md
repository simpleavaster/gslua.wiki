These are functions that are already made for you.
## Console
**client.log(...)**

>Outputs ... to the console

>Example:
>`client.log("Hello!")`

>Output: 
>[gamesense] Hello!

**client.exec(...)**

>Execute console command(s)

>Example:
>`client.exec("say Hello!")`

>Output: 
>avaster: Hello!

**client.cvar_get(cvar)**

>Returns the value of cvar

>Example:
>`client.log('My name: ', client.cvar_get('name'))`

>Output: 
>[gamesense] My name: avaster


***


## Other
**client.is_enemy(userid)**

>Returns true if the userid is on the enemy team

**client.is_local_player(userid)**

>Returns true if the userid is your userid

**client.get_player_name(userid)**

>Returns the players name from userid or nil on failure

**client.read_entity_prop(entindex, netvar)**

>Returns value of the netvar on the entity

>Example:
>`client.log('Health: ', read_entity_prop(myentindex, "m_iHealth"))`

>Output: 
>[gamesense] Health: 100 

**client.userid_to_entindex(userid)**

>Returns an entindex from userid
