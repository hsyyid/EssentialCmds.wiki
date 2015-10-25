**Commands**

    /home [homeName] - Teleports Home
    /sethome [homeName] - Sets Home
    /homes [pgNo] - Lists all Homes.
    /delhome [homeName] - Deletes Specified Home
    /deletehome [homeName] - Deletes Specified Home
    /heal - Heals you to full health.
    /feed - Fills up all your hunger bars.
    /heal [player] - Heals the player to full health
    /feed [player] - Fills up all the player's hunger bars.
    /spawn - Teleports to Spawn
    /setspawn - Sets Spawn
    /tpa [player] - Sends a request to specified player to teleport to them.
    /tpaccept - Accepts the most recent tpa request in the last 10 seconds.
    /tpahere [player] - Sends a request to specified player for them to teleport to you.
    /tpadeny - Denies the most recent tpa request in the last 10 seconds.
    /broadcast [message] - Broadcast's specified message to all players on a server.
    /tphere [player] - Teleport specified player to your location.
    /setwarp [warp name] - Sets warp with specified name
    /warps [pgNo] - Lists warps
    /warp [warp name] - Warps to specified warp.
    /delwarp or /deletewarp - Deletes specified warp
    /afk - Sets you to AFK. The next time you move, you'll no longer be AFK.
    /sudo [player] [command] - Forces specified player to run the command,
    if they do not have the permission sudo.exempt
    /powertool [command] - This command binds the command specified to the item in your hand.
    If you'd like to remove it you can do /powertool again with the same item in your hand.
    /mail [player] [message] - Mails the specified message to the player. 
    /listmail [pgNo] - Lists new mail. pgNo is an optional argument.
    NOTE: Once you read mail, it disappears.
    /readmail [number] - This will get and send you the mail at this index (if there is one).
    [/message, /m, /msg] [player] [message] - This will send a private message 
    to the specified player.
    /r - Replies to most recent private message
    [/gamemode, /gm] [mode] - This will set your game mode to the mode specified. It takes
    letters, numbers, and full gamemode names. For example: /gm c, /gm 1, /gm creative
    /motd - Sends you the server's motd
    /kick [player] [reason] - Kicks specified player.
    /ban [player] [reason] - Bans specified player.
    /repair - Repairs the item in your hand (Currently doesn't work with enchanted items)
    /mute [player] [time] [time unit] - Mutes player for specified time.[Time Unit can be
    m for min, s for sec, h for hour, or d for days]
    /unmute [player] - Unmutes specified player
    /kill - Kills yourself
    /kill [player] - Kills specified player
    [/tppos, /teleportpos, /teleportposition] [player] <x> <y> <z> - Teleports specified
    player to coords. (If not specified will teleport you)
    /weather [weather] [duration] - This will change the weather in the world you are in
    to what you put in. Possible values: clear, sun, storm, rain.
    /time [ticks|time] - Sets the current time in your world to specified time
    /back - Teleports you to the last place where you died.
    /unban | /pardon [player] - Unbans player
    /hat - Puts the item in your hand as your helmet/hat.
    /getpos - Gets your current positon
    /getpos <player> - Gets the specified player's position.
    /fly - Toggles your ability to fly
    /fly <player> - Toggles player's ability to fly
    [/smite | /lightning | /thor] <player> - Spawns a lightning bolt where you are, or
    if you specify a player, it will hit them.
    /speed <multiplier> - Increases your flying and walking speed by the multiplier.
    /jump - Teleports you to the block you're looking at (range is 350 blocks)
    [/ignite] | [/fire] - Ignites you in flame for 100 ticks.
    [/ignite] | [/fire] <player> - Ignites specified player in flame for 100 ticks.
    /more - Sets the item(s) in your hand to be a full stack of the same item.
    /nick <nick> - Sets your nickname [Requires PEX to be installed]
    /mobspawn | /entityspawn <amount> <mob name> - Spawns specified amount of mob where 
    you're looking.
    Note this only works for Vanilla mobs at the moment.
    /enchant <level> <enchantment name> - Enchants the item in your hand.
    /speed <player> <multiplier> - Changes the speed of the specified player.
    [/whois], [/seen] <player> | <player name> - Gives you info on the specified player.
    Including their ontime, last time on, UUID, real name, etc.
    /playerfreeze <player> - Freezes player.
    /butcher - Kills all hostile mobs in your world.
    /tpworld <name> <player> - Teleports you to the world specified, or if
    specified, teleports the specified player to the world you specify.
    /worlds - Lists all worlds (by name)
    /createworld <name> <environment> <gamemode> <difficulty> - Creates
    world under specified name, with all specified characteristics.
    [/deleteworld], [/delworld] <name> - Disables specified world.
    /rtp - Picks a random location to teleport you to.

**Permissions**

    home.use
    home.set
    home.list
    home.delete
    heal.use
    feed.use
    heal.others
    feed.others
    spawn.use
    spawn.set
    tpa.use
    tpa.accept
    tpahere.use
    tpadeny.use
    broadcast.use
    tphere.use
    color.chat.use
    color.sign.use
    warp.set
    warps.list
    warp.use
    warp.delete
    warps.use.sign
    afk.use
    sudo.use
    sudo.exempt
    powertool.use
    afk.kick.false [This player is exempt from being kicked for being AFK]
    mail.use
    mail.list
    mail.read
    message.use
    message.respond
    gamemode.use
    motd.use
    kick.use
    ban.use
    repair.use
    mute.use
    unmute.use
    kill.use
    teleport.pos.use
    teleport.pos.others
    weather.use
    time.set
    back.use
    unban.use
    hat.use
    getpos.use
    getpos.others
    fly.use
    fly.others
    lightning.use
    speed.use
    jump.use
    ignite.use
    ignite.others
    more.use
    nick.use
    mobspawn.use
    enchant.use
    speed.others
    whois.use
    playerfreeze.use
    butcher.use
    tpworld.use
    worlds.list
    world.create
    world.delete
    rtp.use
