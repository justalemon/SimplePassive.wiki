All of the commands are server sided.

# Unrestricted

## /passivetoggle

* Parameters:
  * This command does not take any parameters.

Toggles the activation of Passive Mode for the current player. This command is server sided but can only be executed by clients.

# Restricted

## /passiveoverride \<id\> \<activation\>

* Parameters:
  * id (int): The Server ID of the Client.
  * activation (int): The value to set (0 is disabled, anything else is enabled).

Overrides the Passive Mode Activation of a user. In other words, it doesn't allow the player to change the passive mode of itself, even if he is allowed via ace's. This is meant to be used temporarily as a moderation action (for example, enabling passive by force to players that are ramming other users).

## /passiveclear \<id\>

* Parameters:
  * id (int): The Server ID of the Client.

Removes an Override from a player, allowing him to change the passive mode once again via /passivetoggle.

## /passiveoverrides

* Parameters:
  * This command does not take any parameters.

Lists the current overrides set.
