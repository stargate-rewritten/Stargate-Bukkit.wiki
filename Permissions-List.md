_The below are permission nodes; for more information, see [this](https://luckperms.net/wiki/Usage#permission)._

# Permission Presets
The presets provided below are groupings of permission nodes that should satisfy most use cases.<br>
> **If you require a full list of all possible permission nodes, see this [link](https://github.com/stargate-bukkit/Stargate-Bukkit/blob/completeRefactor/src/main/resources/plugin.yml#L14-L224).**

## `sg.preset.user`
**This preset is intended to be given to players who will be using -- but not making -- stargates.**<br>
Users with this node are able to make use of all already-created, normal, stargates in the world.

## `sg.preset.gatemaker` (inherits user)
**This preset is intended to be given to players who will be making basic stargates for personal usage.**<br>
Users with this node are able to create and destroy stargates on their own personal (username-based) network.

## `sg.preset.terminaluser` (inherits gatemaker)
> ⚠️ NOT YET IMPLEMENTED!

**This preset is intended to be given to players who may wish to connect to an already-made terminal.**<br>
Users with this node are able to connect to gates on the main terminal network.

## `sg.preset.terminalmaker` (inherits terminaluser)
> ⚠️ NOT YET IMPLEMENTED!

**This preset is intended to be given to any staff who will be involved in making / administrating a terminal system in spawn.**<br>
Users with this node are able to create new portals on the main terminal network.

## `sg.preset.builder` (inherits gatemaker)
**This preset is intended to be given to any staff who will be involved in making advanced stargates for server usage.**<br>
Users with this node will be able to create gates on the default (central) network.<br>
They will also be given access to the `a`, `b`, `n`, `s`, `u`, `i`, and `v` flags.

## `sg.preset.moderator` (inherits builder)
**This preset is intended to be given to staff who will be moderating stargate usage amongst players.**<br>
Users with this node will be able to bypass all portal restrictions, destroy any gates, etc.<br>
They will also be able to create portals on any networks, and use the `f` and `r` flags.

## `sg.preset.admin` (inherits moderator)
**This preset is intended to be given to admins tasked with configuring stargate and its permissions.**<br>
Users with this node will be able to preform various technical (administrative) tasks.