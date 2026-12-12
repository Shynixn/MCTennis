# Changelog

## Release 7.48.0

### Changes

* Shynixn/BlockBall#777 Added support for Minecraft 26.4.x

---

## Release 7.47.0

### Changes

* Shynixn/BlockBall#742 Added a way to spawn balls outside of games. Check out the [new wiki page](https://shynixn.github.io/MCTennis/wiki/site/spawns/) to find out how the spawns feature works.

### Bugs/Issues

* Shynixn/BlockBall#773 Fixed gamemode spectator players could interact with the ball.

---

## Release 7.46.0

### Changes

* Shynixn/BlockBall#739 Added a new /mctennis rejoin command to rejoin the last game you played if it is still running. This command will also restore you to the same team you played on. This is not enabled per default and you need to give players the new permission mctennis.rejoin.<arena_name> to allow them to use it. You can also give the permission /mctennis.rejoin.* to allow players to rejoin any arena they played in.

## Release 7.45.0

### Changes

* Shynixn/BlockBall#768 Added support for Minecraft 26.3.x

---

## Release 7.44.3

### Changes

* #763 Updated the GeyserMC zip file to support the latest GeyserMC by switching to mapping files for the ball texture.
* #722 Changed `/mctennis club join <arena> <club>` to support referee now. Club VS club games can now also be played with a referee. The referee does not need to be a member of any club and just uses "referee" as the club name.

### Bugs/Issues

* #765 Fixed ball is not correctly dereferenced when a player leaves the game while grabbing it.

---

## Release 7.44.1

### Changes

* Shynixn/BlockBall#757 Added a new property to the ball file called dribblingWhileGrabbedEnabled, which plays a dribble animation while a player is moving while grabbing a ball if enabled. This allows to setup games similar to BasketBall.
* Shynixn/BlockBall#757 Improved display of the ball in inventory while grabbing a ball.
* Shynixn/BlockBall#755 Changed the ball wiki page to reflect the new changes.
* Shynixn/BlockBall#755 Readded camera-based steering to the engine. You can now configure per interaction type if the player can control the pitch and spin of the ball by moving their camera after shooting it.

### Bugs/Issues

* Shynixn/BlockBall#760 Fixed ball glitches in Minecraft version 1.8.8 - 1.13.0

---

## Release 7.42.0

### Changes

* Shynixn/BlockBall#753 Added new logging settings to the config.yml. It is highly recommended to delete the config.yml to let it be recreated.
* Shynixn/BlockBall#753 You can now configure the log level of MCTennis for the main server console and MCTennis-only log file found in the /plugins/MCTennis/logs folder.
* Shynixn/BlockBall#753 Log levels can be switched without server shutdown and applied via the /mctennis reload command. This is useful for cases where you want to actively investigate something using DEBUG mode.

### Bugs/Issues

* Shynixn/BlockBall#752 Fixed html color codes did not work in standard chat messages.

---

## Release 7.41.1

### Changes

* Shynixn/BlockBall#527 Replacing the entire tennis ball physics engine with the new 2026 tennis ball engine.
* Shynixn/BlockBall#527 All information can be found on this new [wiki page](https://shynixn.github.io/MCTennis/wiki/site/ball/)
* Shynixn/BlockBall#527 The tennis ball is no longer tied to the arena and can be configured in the new ``plugins/MCTennis/ball`` folder.
* Shynixn/BlockBall#527 Added new tennis ball properties and replaced existing ones to make it more realistic.
* Shynixn/BlockBall#527 The tennis ball can now be configured to have a realistic bounce, spin, and friction.
* Shynixn/BlockBall#527 The tennis ball now bounces off walls and players in a more realistic way.
* Shynixn/BlockBall#527 Added configurable tennis ball interactions. You can now configure to take sprinting, sneaking, selected hotbar slots, and more into account when interacting with the tennis ball. e.g. the tennis ball can be shot further while sprinting, the tennis ball can do a left curve when the left slots are selected
* Shynixn/BlockBall#527 The [developer api](https://shynixn.github.io/MCTennis/wiki/site/api/) has changed. You can now spawn tennis balls outside of games and use it for other minigames or purposes on your server.
* Shynixn/BlockBall#744 Added support for Minecraft 26.2
* Shynixn/BlockBall#743 Added a new flag to allow or deny block and items interactions during MCTennis in Minigame mode.

---

## Release 1.0.0

### Changes

* Initial release of MCTennis

---
