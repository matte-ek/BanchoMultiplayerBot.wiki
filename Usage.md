# General
### Creating/Joining a lobby
While creating/joining a lobby, you should pick the `Auto Host Rotate` preset. If you don't, no AHR behaviours will be selected, and you will need to add them manually, see extra notes below. To join an existing channel, fill out the channel field with `#mp_<channel-id>`. If this field is left out blank, a new room will be created. You can get the channel id from the multiplayer link.

### Dashboard
In here you can see an overview of the current bot stats. You can also see the current connection to Bancho, which is osu!'s multiplayer server. The lobby count is maxed out to 4 unless a bot account is used, this is due to osu! restrictions.

Here you may also connect the bot if unconnected, save the current configuration to disk, restart it or just exit the bot. The bot will automatically save the current state/config if restarting/exiting. The restart button is/was used to kick the bot back into a working state if something went very wrong, this shouldn't normally have to be used.

### Lobby Configuring
Behaviours should in most cases not be touched, unless you actually want to remove the feature, in which case go ahead. 

The star rating error margin allows you to pick an SR range the bot will allow, even if it exceeds/goes under the allowed SR. For example, having the max SR set to 5, with an error margin set to 0.1 will allow maps up to 5.1, while still showing 5 in the regulations.

The join link is only used for the banner feature (see the Advanced page), and is not required for normal operation. 

### Behaviours
Lobby behaviours are modules that each have a specific task within managing the lobby, such as AntiAfk, AutoHostRotate etc. If you want to for example disable AntiAfk you can remove that module from the lobby (important note below!). The auto host rotate preset in the create lobby section will enable all relevant behaviours required by default.

Change in behaviours will NOT update until the lobby/bot is restarted. The easiest way to deal with this right now is just hitting the Restart button in the dashboard.

The `FunCommands` behaviour handles gimmick commands such as `!playtime` and `!playstats`, and is not essential for auto host rotate.

### Extra Notes

* The bot will automatically save the current lobbies (with their channel and queue) when closed by hitting the "Exit" button in the Dashboard. This means that you can for example update the bot, and then restart it without affecting the user experience and minimize downtime. If you for some reason want to restart it without this, remove the lobby_states.json file in the bot directory.



# Settings
## General
Most things in here are pretty self-explanatory. A Discord webhook may be provided to send "critical" bot information, such as network failures.