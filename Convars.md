# General

## simplepassive_default

* Type: int
* Default: 0

The default activation status of Passive Mode. A value of 0 will disable passive mode for new players, while anything else will enable it by default.

## simplepassive_debug

* Type: int
* Default: 0

If debugging information should be shown on the screen. A value of 0 will disable it, while anything else will enable it.

# Gameplay

## simplepassive_alpha

* Type: int
* Default: 200

Sets the Alpha or Transparency value of the entities that have passive mode enabled.

## simplepassive_disablecombat

* Type: int
* Default: 0

If the combat between players should be disabled. A value of 0 will keep it enabled, while anything else will disable it.

## simplepassive_makeinvincible

* Type: int
* Default: 0

If the player with passive mode enabled should be set invincible. A value other than zero will make the player invincible. Available in version 1.2 and higher.

## simplepassive_cooldown

* Type: int
* Default: 0

The cooldown every time the players change their own cooldowns, in milliseconds. Does not applies to server exports, only to client invoked events and commands. Available in version 2.0 and higher.
