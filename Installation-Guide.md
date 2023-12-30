# First-time installations
## Core Plugin
Modern SG releases are designed to be as intuitive as possible; simply drag and drop a Stargate `.jar` into your plugins folder.<br>
**Our flagship edition of Stargate is available for the Bukkit/Spigot/Paper ecosystem; downloads for it can be found [here](https://sgrewritten.org/download).**

Having said that, we also support several other platforms; downloads for them can be found below:

>  [!CAUTION]
>
> This documentation is ONLY for the Stargate-Rewritten edition!<br>Other editions will likely have different features and may or may not be compatible.

> [!TIP]
>
> Stargate-Rewritten is capable of importing data from all bukkit-compatible stargate plugins made since 2013.<br>If you have old data, try swapping out your stargate folder with a copy of your old one and seeing what happens!
>
> > :information_source:**NOTE**
> >
> > Your old permissions (`stargate.<>`) will be handled where possible; it is, however, strongly advised to upgrade to the the new `sg.<>` permission system (found [here](https://github.com/stargate-bukkit/Stargate-Bukkit/wiki/Permissions-List)).

**Edition**|Status|**Supported MC Versions**|**Platform**|**Link**
:-----|:-----|:-----|:-----|------
**Stargate-Rewritten**|🔵 [ALPHA](https://sgrewritten.org/rewrite)|`1.17+`|[Bukkit/Spigot/Paper](https://papermc.io/downloads)|[Link](sgrewritten.org/discord)
**Stargate-Unwritten**|:black_circle: PRE-ALPHA|`1.20.4+`|[Forge](https://neoforged.net/), [Fabric](https://fabricmc.net/), [Sponge](spongepowered.org), [Minestom](https://minestom.net/)|[Link](sgrewritten.org/WIP)
**Stargate-Bukkit**|🟡 [FROZEN RELEASE](https://sgrewritten.org/legacy)|`1.17-1.20.4`|[Bukkit/Spigot/Paper](https://papermc.io/downloads)|[Link](sgrewritten.org/download)
**Stargate-ESR**| 🟡 [EXTENDED SERVICE](https://sgrewritten.org/esr) |`<1.16.5`|[Bukkit/Spigot/Paper](https://papermc.io/downloads/all)|[Link](sgrewritten.org/esr)
**Stargate-Sponge**|🟠 DEPRECATED|`1.11-1.12.2`|[Sponge](https://spongepowered.org/downloads/spongevanilla?minecraft=1.12.2)|[Link](https://ore.spongepowered.org/pie_flavor/Stargate)
 **Stargate-hMod**      |🔴 END OF LIFE|`Alpha v1.2.0_02 - Beta 1.1_02`|[Hmod](http://hey0.net/minecraft/)|[Link](https://github.com/stargate-bukkit/Stargate-Hmod/tags)

### Setup
Restart your server after installing the plugin; a config.yml file will appear in the "Stargate" folder of your plugins directory.<br>
The default settings and permissions should suffice for most basic use-cases.

For more information about configuring stargate, see [this](https://github.com/stargate-bukkit/Stargate-Bukkit/wiki/Configuration-Guide#configyml).<br>
For a list of [permission nodes](https://luckperms.net/wiki/Usage#permission) you can use to control which features users have access to, see [this](https://github.com/stargate-bukkit/Stargate-Bukkit/wiki/Permissions-List).

### Databases
By default, StarGate will use a `sqlite` (.db) file to store its data.<br>
If you are using bungee, such a file can support cross-server gates using a simplified protocol (`u`).

If you would like to make use of more complicated cross-server gates (`i`), you will need a relational database.<br>
For more information about setting up such a database, see this guide on [installing](https://dev.mysql.com/doc/refman/5.7/en/installing.html) and [using](https://dev.mysql.com/doc/refman/5.7/en/tutorial.html) mysql.

## Add-ons
Stargate's core adheres to a strict [design philosophy](https://sgrewritten.org/philosophy); some potentially interesting features are not present in the core, and have instead been implemented in official modules. Additionally, over time, some developers have made their own addons within the stargate ecosystem.

> **A list of Modules and Addons for Stargate may be found [here](https://sgrewritten.org/addons)!**
>
> To install an addon/module, simply take the addon/module's jar and put it in your plugins folder.<br>The addon/module and Stargate should do the rest, but note that there may be some addon/module config files.