# First-time installations
## Core Plugin
Modern SG releases are designed to be as intuitive as possible; simply drag and drop a Stargate `.jar` into your plugins folder.<br>
**Our flagship edition of Stargate is available for the Bukkit/Spigot/Paper ecosystem; downloads for it can be found [here](https://www.spigotmc.org/resources/stargate.87978/history).**

Having said that, we also support several other platforms; downloads for them can be found below:
**Status**|**Supported MC Versions**|**Platform**|**Link**
:-----|:-----|:-----|:-----
**Release Candidate**|`1.15+`|[Bukkit/Spigot/Paper](https://papermc.io/downloads)|[Link](https://www.spigotmc.org/resources/stargate.87978/history)
**[Long Term Support](https://en.wikipedia.org/wiki/Long-term_support)**|`1.9.0-1.14.4`|[Bukkit/Spigot/Paper](https://pastebin.com/Tdm5nYzA)|[Link](https://github.com/PseudoKnight/Stargate-Bukkit/releases)
**[Long Term Support](https://en.wikipedia.org/wiki/Long-term_support)**|`1.11-1.12.2`|[Sponge](https://www.spongepowered.org/downloads/spongevanilla)|[Link](https://ore.spongepowered.org/pie_flavor/Stargate)
[End of Life](https://en.wikipedia.org/wiki/End-of-life_product)|`Beta 1.2 - 1.8.9`|[Bukkit/Spigot/Paper](https://papermc.io/api/v2/projects/paper/versions/1.8.8/builds/444/downloads/paper-1.8.8-444.jar)|[Link](https://github.com/TheDgtl/Stargate-Bukkit)
[End of Life](https://en.wikipedia.org/wiki/End-of-life_product)|`Alpha v1.2.0_02 - Beta 1.1_02`|[Hmod](http://hey0.net/minecraft/)|[Link](https://github.com/stargate-bukkit/Stargate-Hmod/tags)
[Pre-Alpha](https://en.wiktionary.org/wiki/pre-alpha_version)|`N/A`|[Forge](https://files.minecraftforge.net/net/minecraftforge/forge/)|Link
[Pre-Alpha](https://en.wiktionary.org/wiki/pre-alpha_version)|`N/A`|[Pocketmine-MP](http://www.pocketmine.net/)|Link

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
Several devs have made some add-ons to expand stargate's functionality; you can install them as you would any other plugin.<br>
Most add-ons will create a `sg_addonName.yml` file in your StarGate folder, which you can use to configure their extra features.

Major addons can be found here:

**Status**|**Supported SG Versions**|**Name**|**Lead Author**|**Link**
:-----|:-----|:-----|:-----|:-----
**Beta**|`0.10.X`|SG-Dynmnap|Ghost-chu |[Link](https://github.com/stargate-bukkit/SG-Dynmap)
**Beta**|`0.8.X`|SG-Methodscript|PseudoKnight |[Link](https://github.com/stargate-bukkit/SG-MethodScript)
Alpha|`0.7.X`|SG-Command|EpicKnarvik97 |[Link](https://github.com/stargate-bukkit/SG-Command)
Pre-Alpha|`NA`|SG-Extended|TBD |[Link](https://github.com/stargate-bukkit/SG-Extended)
Pre-Alpha|`NA`|SG-Generation|TBD |[Link](https://github.com/stargate-bukkit/SG-Generation)
Pre-Alpha|`NA`|SG-Towny|Pheotis |Link
Pre-Alpha|`NA`|SG-PAPI|TBD |Link
Pre-Alpha|`NA`|SG-EngineHub|TBD |[Link](https://github.com/stargate-bukkit/SG-EngineHub)

# Upgrading previous installations.
Modern versions of StarGate ship with a robust legacy conversion script! Your old gate data, settings, etc. will be imported!<br>
Simply replace your old stargate.jar with a new one and restart your server; this works with the following products:

**Level of Support**|**Product / Author**
:-----|:-----
Full|[EpicKnarvik97's Stargate Rewrite](https://git.knarcraft.net/EpicKnarvik97/Stargate)
Full|[All Old Versions of the Stargate-Bukkit Project](https://github.com/stargate-bukkit/Stargate-Bukkit)
Full|[PseudoKnight's Fork](https://github.com/PseudoKnight/Stargate-Bukkit)
Partial|[Drakia's Original Port](https://github.com/TheDgtl/Stargate-Bukkit)
Untested|[The Entire Drakia Ecosystem](https://github.com/stargate-bukkit/Stargate-Bukkit/network/members)
Untested|[Pie_Flavour's Sponge Port]()
Minimal (Settings Only)|[Dinnerbone's Original Stargate for Hmod](https://github.com/stargate-bukkit/Stargate-Hmod)

Note that your old permissions (`stargate.<>`) will be handled wherever possible.<br>
Having said that, we suggest upgrading to the new `sg.<>` permission system (found [here](https://github.com/stargate-bukkit/Stargate-Bukkit/wiki/Permissions-List)).