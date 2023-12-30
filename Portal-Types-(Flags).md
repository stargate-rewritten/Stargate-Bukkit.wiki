## [A]lways-On

Always-on gates are always active; that is to say, they will always display their traversable material.<br>
Activators (buttons or coral) will not automatically be placed for Always-On gates..

Generally, always-on gates are used in spawns and server-builds.<br>
By default, they are available to users with the `sg.preset.builder` node.
## [B]ackwards
Backwards gates are functionally backwards; when exiting at a backwards gate, users will teleport to the side opposite to the sign.<br>
<img src="https://i.imgur.com/dhzDWEi.png" alt="B flag visualisation" width=50% />

Generally, backwards gates are used in spawns and server-builds as a way to hide signs.<br>
By default, they are available to users with the `sg.preset.builder` node.
## [C]ountdown
> [!CAUTION]<br>This flag breaks part of the [design philosophy](sgrewritten.org/philosophy), and is therefore **part of the [Stargate Mechanics Module](sgrewritten.org/mechanics)!**`

> [!IMPORTANT]<br>This flag uses the following ***custom syntax***:
>
> > `C[0d0h0m0s]` entered on a portal sign's flags line.<br>The contents of the brackets are the time until the gate closes, in days, hours, mins, and seconds.<br>For example, the following is a valid portal sign combining the F flag, the B flag, and the D flag:
> >
> > ```
> > Origin
> > Destination
> > Network
> > FD[8d32m]B
> > ```

> [!NOTE]<br>This flag is incompatible with the `A` flag.
>
> This flag destroys the portal on which the flag was applied, after a set period of time.

The `C` flag keeps a portal's iris open for a specified amount of time.

If a short period of time is specified, this effectively results in a longer portal cooldown.<Br>If a long period of time is specified, this effectively results in a temporary `A` portal every time this is activated.

## Self [D]estruct
> [!CAUTION]<br>This flag breaks part of the [design philosophy](sgrewritten.org/philosophy), and is therefore **part of the [Stargate Mechanics Module](sgrewritten.org/mechanics)!**`

> [!IMPORTANT]<br>This flag uses the following ***custom syntax***:
>
> > `D[0d0h0m0s]` entered on a portal sign's flags line.<br>The contents of the brackets are the time until destruction, in days, hours, mins, and seconds.<br>For example, the following is a valid portal sign combining the A flag, the B flag, and the D flag:
> >
> > ```
> > Origin
> > Destination
> > Network
> > AD[8h32s]B
> > ```

This flag destroys the portal on which the flag was applied, after a set period of time.

Note that the gate is not physically destroyed, but rather, is deactivated. <br>Also, note that this action will occur regardless of chunk loading.

## [E]lectrified

`🧩 Add-on` `⛔ Not Yet Implemented`
## [F]ree
By default, players using Free gates will not be charged the `usageCost` specified in the config.

Generally, free gates are used for server utilities.<br>
By default, they are available to users with the `sg.preset.moderator` node.
## [G]enerate
`🧩 Add-on` `⛔ Not Yet Implemented`
## [H]idden
Hidden gates do not appear on the sign interfaces of networked portals on their network.

Generally, the hidden flag is used on various networks to hide fixed gates or infrequently used portals.<br>
By default, they are available to users with the `sg.preset.gatemaker` node.
## [I]nterserver
A brand new feature in SG Rewritten, Interserver gates leverage a new protocol to extend normal gate behaviour across your network! `i` gates work on Waterfall and Bungee proxies, and require a remote relational database to function.

Simply make any portal as you normally would, only this time, include the `i` flag.<br>
To connect to it, use normal syntax; just be cognizant that `i` portals will only be able to see other portals if they also have the `i` flag.

Generally, `i` portals are used to link server utilities across a network.<br>
By default, they are available to users with the `sg.preset.builder` node.
## J
`🟢 Unused`
## K
`🟢 Unused`
## [L]ibrary
`🧩 Add-on` `⛔ Not Yet Implemented`
## M
`🟢 Unused`
## [N]o Network
No-Network gates are normal gates, with normal networks -- the only difference is that the network is hidden on the sign.

`n` portals used rarely; sometimes in spawns, and sometimes in maze-like minigames.<br>
By default, they are available to users with the `sg.preset.builder` node.
## T[O]ggle
`⛔ Not Yet Implemented`
## [P]rivate
Private gates are gates on your personal network that you, and only you, can see and use.<br>
Other users will not be able to activate private gates; additionally, they will not be able to use them as their destination.

Generally, private gates are used on personal networks for private utilities (farms, bases, etc.).<br>
By default, they are available to users with the `sg.preset.gatemaker` node.
## [Q]uiet
By default, whenever a player interacts with a stargate, certain messages are sent to chat.<br>
For example, "Gate Destroyed", "Gate Created", "Teleported", etc.

When gates have the `Q` flag, these messages are hidden; perfect for roleplay servers!<br>
By default, `Q` gates are available to users with the `sg.preset.builder` node.
## [R]andom
Random gates are similar to always-on gates, except for one key thing; they don't have a fixed (or selectable) destination.<br>
When a user enters a random gate, the gate will choose a random gate on its network to teleport said user to.

Generally, random gates are used for RTP systems, build showcases, and minigames.<br>
By default, they are available to users with the `sg.preset.moderator` node.
## Force-[S]hown
Certain types of portals are inaccessible and/or hidden to normal users.<br>
These include gates with the `P` flag and the `H` flag.

`S` gates forcefully show any such gates on their network; if a `S` gate is on a network with a `P` gate, normal users will be able to access that `P` gate through the `S` gate.

`S` gates are often used for certain types of server utilities.<br>
By default, they are available to users with the `sg.preset.moderator` node.
## [T]erminal
`⛔ Not Yet Implemented`
## Legacy B[U]ngee 
`⚠️ Deprecated`<br>
Before the `i` protocol was developed, old versions of StarGate took a much simpler approach to interserver teleportation.<br>
The `u` flag is very antiquated, and uses a completely different sign format that is disparate to all other flags and gates in this plugin.

`u` portals can be made with the following sign formatting.<br>
Note that they can not connect to any other stargate portal, with the sole exception being another `u` gate.

```
Portal Name
Destination Portal Name
Destination Server Name
FLAGS
```

`u` gates primarily exist for reverse compatibility reasons; legacy imports will keep existing bungee gates and transform them into this format. Apart from that, `u` gates are sometimes used for their simple protocol; they can be used without the need for a remote relational database.

By default, they are available to users with the `sg.preset.builder` node.
## In[V]isible
`🧩 Add-on` `⛔ Not Yet Implemented`
## W
`🟢 Unused`
## X
`🟢 Unused`
## Y
`🟢 Unused`
## Z
`🟢 Unused`