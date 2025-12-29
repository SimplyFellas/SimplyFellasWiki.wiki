<link rel="stylesheet" href="Styles/Stylesheet.css">

<div class="wiki-content">

<a href="Wiki Homepage" class="nav-back">← Back to Wiki Home</a>

# How to Create a SimplyFellas Server

Welcome to the comprehensive guide on creating a SimplyFellas dedicated server! This tutorial will walk you through the complete process of setting up your own server, from initial installation to final configuration. Whether you're hosting for friends or running a public server, this guide has everything you need to get started.

## About

This guide covers the complete process of creating a dedicated SimplyFellas server, including:
- Installing the correct NeoForge version
- Setting up mods, configurations, and datapacks
- Removing client-side only mods
- Configuring server settings for optimal performance
- Optional enhancements and server management

---

## Prerequisites

Before you begin, ensure you have:

- **Java 17 or higher** (Java 21 recommended) - Required for Minecraft 1.21.1
- **A SimplyFellas installation** - Download from [CurseForge](https://www.curseforge.com/minecraft/modpacks/simplyfellas)
- **Sufficient system resources:**
  - **Minimum:** 8GB RAM (4-6GB allocated to server)
  - **Recommended:** 16GB+ RAM (8-12GB allocated to server)
  - **Storage:** 10GB+ free space (SSD recommended)
- **Network access** - Port forwarding knowledge if hosting remotely

---

## Step 1: Install NeoForge Server

First, you need to install the correct version of NeoForge that matches SimplyFellas.

### Finding the Correct Version

Check your modpack's launcher for the NeoForge version. **As of SimplyFellas version 1.5.3, the correct NeoForge version is 21.1.217.**

[Download NeoForge 21.1.217 Installer →](https://maven.neoforged.net/releases/net/neoforged/neoforge/21.1.217/neoforge-21.1.217-installer.jar)

### Installation Process

1. Launch the NeoForge installer JAR file
2. Select **"Install server"** from the installation options
3. Choose an **empty folder** for your server installation (e.g., `C:\ExampleServer` or `/home/user/minecraft-server`)
4. Complete the installation

<img src="Wiki/Create a Server/InstallServer.gif" alt="Installing NeoForge Server" class="inline-image">

**Important:** Make sure you're installing a **server** installation, not a client installation. The installer will create the necessary server files and libraries.

---

## Step 2: Copy Modpack Files

Now you need to copy all the modpack files from your SimplyFellas installation to your server folder.

### What to Copy

Copy the following folders and files from your SimplyFellas installation to your server folder:

- **`mods/`** folder - Contains all mod JAR files
- **`config/`** folder - Contains all mod configurations
- **`datapacks/`** folder - Contains all datapacks (we'll move these later)

### Copying Process

1. Navigate to your SimplyFellas installation directory (typically in your launcher's instances folder)
2. Copy the `mods`, `config`, and `datapacks` folders
3. Paste them into your server folder

<img src="Wiki/Create a Server/CopyData.gif" alt="Copying Modpack Data to Server" class="inline-image">

**Tip:** On Windows, you can use `Ctrl+C` and `Ctrl+V`. On Linux/Mac, use `cp -r` command in terminal.

---

## Step 3: Remove Client-Side Mods

This is a critical step! Many mods in SimplyFellas are client-side only and will cause errors or crashes if left on the server. You must remove these mods from the server's `mods` folder.

### Why Remove Client-Side Mods?

Client-side mods are designed to run only on the player's computer and interact with graphics, UI, and client-side features. They don't need to run on the server and can cause:
- Server startup errors
- Compatibility issues
- Unnecessary resource usage
- Version conflicts

### Complete Client-Side Mod List (SimplyFellas 1.5.3)

Remove the following mods from your server's `mods` folder:

#### UI & Visual Mods
- **Advancement Plaques** - `AdvancementPlaques-1.21.1-neoforge-1.6.8.jar`
- **Better Advancements** - `BetterAdvancements-NeoForge-1.21.1-0.4.3.21.jar`
- **BetterF3** - `BetterF3-11.0.3-NeoForge-1.21.1.jar`
- **Controlling** - `Controlling-neoforge-1.21.1-19.0.5.jar`
- **Durability Tooltip** - `durabilitytooltip-1.1.6-neoforge-mc1.21.jar`
- **Enchantment Descriptions** - `enchdesc-neoforge-1.21.1-21.1.9.jar`
- **Legendary Tooltips** - `LegendaryTooltips-1.21.1-neoforge-1.5.5.jar`
- **Longer Chat History** - `LongerChatHistory-neoforge-1.7.jar`
- **Mod Menu** - `Mod Menu (NeoForge Edition) 1.21.1-1.0.2.jar`
- **Shulkerbox Tooltip** - `shulkerboxtooltip-neoforge-5.1.8+1.21.1.jar`
- **Smithing Template Previewer for JEI/EMI** - `smithingtemplateviewer-1.0.3.jar`

#### Graphics & Rendering Mods
- **Athena** - `athena-neoforge-1.21-4.0.2.jar`
- **BetterGrassify** - `BetterGrassify-1.7.0+neoforge.1.21.1.jar`
- **Borderless Window** - `borderless-neoforge-1.21.4-1.7.3-all.jar`
- **Colorwheel Patcher** - `colorwheel_patcher-neoforge-1.0.3+mc1.21.1.jar`
- **Colorwheel** - `colorwheel-neoforge-1.1.1+mc1.21.1.jar`
- **Continuity** - `continuity-3.0.0+1.21.neoforge.jar`
- **Create: Better FPS** - `createbetterfps-1.21.1-1.1.3.jar`
- **Entity Model Features** - `entity_model_features_1.21-neoforge-3.0.7.jar`
- **Entity Texture Features** - `entity_texture_features_1.21-neoforge-7.0.6.jar`
- **Entity Culling** - `entityculling-neoforge-1.9.4-mc1.21.1.jar`
- **Falling Leaves** - `fallingleaves-1.21.1-2.5.1.jar`
- **Fusion** - `fusion-1.2.11d-neoforge-mc1.21.jar`
- **Iris Shader Folder** - `iris_shader_folder-1.2.5-neoforge.jar`
- **Iris Shaders** - `iris-neoforge-1.8.12+mc1.21.1.jar`
- **Item Borders** - `ItemBorders-1.21-neoforge-1.2.5.jar`
- **Lamb Dynamic Lights** - `lambdynamiclights-4.8.7+1.21.1.jar`
- **Not Enough Animations** - `notenoughanimations-neoforge-1.11.1-mc1.21.1.jar`
- **Particle Core** - `particle_core-0.2.6+1.21+neoforge.jar`
- **Sodium Extra** - `sodium-extra-neoforge-0.6.0+mc1.21.1.jar`
- **Sodium Leaf Culling** - `sodiumleafculling-neoforge-1.0.1-1.21.1.jar`
- **Sodium** - `sodium-neoforge-0.6.13+mc1.21.1.jar`
- **Sodium Shadowy Path Blocks** - `sodium-shadowy-path-blocks-neoforge-4.0.0.jar`
- **Visuality** - `visuality-forge-2.1.0.jar`
- **Your Options Shall Be Respected** - `yosbr-0.1.2.jar`

#### Client-Side Features
- **Bridging Mod** - `BridgingMod-2.6.2+1.21.1.neoforge-release.jar`
- **Cherished Worlds** - `cherishedworlds-neoforge-10.1.1+1.21.1.jar`
- **Client Crafting** - `clientcrafting-1.21-1.8.jar`
- **Cut Through** - `CutThrough-v21.1.0-1.21.1-NeoForge.jar`
- **Mouse Tweaks** - `MouseTweaks-neoforge-mc1.21-2.26.1.jar`
- **Zume** - `zume-1.2.1.jar`

#### Menu & Loading Screen
- **Drippy Early Loading Module** - `drippy_early_loading_module_neoforge_3.1.0_MC_1.21.1.jar`
- **Dripping Loading Screen** - `drippyloadingscreen_neoforge_3.1.0_MC_1.21.1.jar`
- **Fancy Menu** - `fancymenu_neoforge_3.8.1_MC_1.21.1.jar`

#### JEI/EMI Addons (Client-Side Only)
- **Just Enough Effect Descriptions** - `jeed-1.21-2.3.2.jar`
- **Just Enough Immersive Multiblocks** - `jeimultiblocks-1.21.1-1.0.6.jar`
- **Just Enough Breeding** - `justenoughbreeding-neoforge-1.21-1.21.1-1.6.2.jar`
- **Just Enough Resources** - `JustEnoughResources-NeoForge-1.21.1-1.6.0.17.jar`

#### Performance & Optimization (Client-Side)
- **Euphoria Patcher** - `EuphoriaPatcher-1.7.8-r5.6.1-neoforge.jar`
- **Fast Boot** - `fastboot-1.21.x-v1.3neo.jar`
- **Fast IP Ping** - `fast-ip-ping-v1.0.8-mc1.21.1-neoforge.jar`
- **GPU Memory Leak Fix** - `gpumemleakfix-1.21-1.8.jar`
- **ImmediatelyFast** - `ImmediatelyFast-NeoForge-1.6.9+1.21.1.jar`
- **More Overlays** - `moreoverlays-1.24.2-mc1.21.1-neoforge.jar`
- **Reese's Sodium Options** - `reeses-sodium-options-neoforge-1.8.3+mc1.21.4.jar`
- **Create: Smart Bounds** - `smart_bounds-1.0.0.jar`

#### Other Client-Side Mods
- **NeoAuth** - `NeoAuth-1.21.1-1.0.1.jar`
- **Modpack Update Checker** - `modpack-update-checker-1.21.1-neoforge-0.15.6.jar`
- **Reactive Music** - `reactivemusic-1.2.2+1.21.1.jar.jar`
- **Searchables** - `Searchables-neoforge-1.21.1-1.0.2.jar`
- **Simple Datapacks** - `simple-datapacks-neoforge-2.3+1.21.1.jar`
- **Simple Discord Rich Presence** - `SimpleDiscordRichPresence-neoforge-87.0.1-build.49+mc1.21.jar`
- **Backpack Tab** - `yukamibackpacktab-1.21.1-1.1.1-neoforge.jar`

### Quick Removal Method

1. Navigate to your server's `mods` folder
2. Search for each mod filename listed above
3. Delete or move them to a backup folder
4. **Double-check** that you haven't accidentally removed a server-side mod

**Tip:** Create a `client-mods-backup` folder and move them there instead of deleting, in case you need to reference them later.

---

## Step 4: Optional Server Enhancements

While not required, these server-side mods can greatly enhance your server experience:

### BlueMap - 3D World Map

[BlueMap](https://curseforge.com/minecraft/mc-mods/bluemap) - Opens a web interface (default port 8100, configurable) that allows players to navigate your entire world in 3D through their web browser. Extremely useful for:
- Server administration
- Player navigation
- World exploration planning
- Showcasing builds

### BlueMap Create Integration

[BlueMap Create Integration](https://curseforge.com/minecraft/mc-mods/create-bluemap) - **Highly recommended** if using BlueMap. This integration allows BlueMap to properly render Create structures and contraptions in the 3D map, making automation setups visible and understandable.

### Minecord for Discord

[Minecord for Discord](https://curseforge.com/minecraft/mc-mods/minecord-for-discord) - Integrates your Minecraft server with Discord through the Discord Developer Portal. Features:
- Two-way chat between Minecraft and Discord
- Server status updates
- Player join/leave notifications
- Customizable channel integration

**Setup:** After inviting the bot to your Discord server, configure the bot's unique key and link it to a specific Discord channel ID in the mod's configuration.

---

## Step 5: Server Configuration

Now it's time to configure your server for optimal performance and gameplay.

### 5.1: Datapacks Setup

Move all datapacks from the root `datapacks` folder into your world's datapack directory:

1. Create or navigate to your world folder (generated when you first run the server)
2. Create a `datapacks` folder inside the world folder:
   ```
   world/
     datapacks/
   ```
3. Move all datapack files from the server root `datapacks` folder into `world/datapacks/`

**Note:** The world folder will be created when you first start the server. You can do this step after the initial server run.

### 5.2: JVM Arguments Configuration

Configure `user_jvm_args.txt` (or `user_jvm_args.txt` in newer NeoForge versions) for optimal server performance. These settings allocate memory and optimize Java's garbage collection.

#### Recommended Configuration

Create or edit `user_jvm_args.txt` in your server root folder with the following settings:

```txt
-Xms12G
-Xmx12G
-XX:+UseG1GC
-XX:+ParallelRefProcEnabled
-XX:MaxGCPauseMillis=200
-XX:+UnlockExperimentalVMOptions
-XX:+DisableExplicitGC
-XX:+AlwaysPreTouch
-XX:G1NewSizePercent=30
-XX:G1MaxNewSizePercent=40
-XX:G1HeapRegionSize=8M
-XX:G1ReservePercent=20
-XX:G1HeapWastePercent=5
-XX:G1MixedGCCountTarget=4
-XX:InitiatingHeapOccupancyPercent=15
-XX:G1MixedGCLiveThresholdPercent=90
-XX:G1RSetUpdatingPauseTimePercent=5
-XX:SurvivorRatio=32
-XX:+PerfDisableSharedMem
-XX:MaxTenuringThreshold=1
```

#### Memory Allocation Guidelines

- **`-Xms` and `-Xmx`**: Set both to the same value (recommended: 8-12GB for SimplyFellas)
  - For 16GB total RAM: Use 8-10GB
  - For 32GB+ total RAM: Use 12-16GB
  - **Important:** Never allocate more than 75% of your total system RAM
- **G1GC Settings**: Optimized for Minecraft server workloads with large memory allocations

### 5.3: Accept EULA and Generate World

1. Run your server for the first time (use `run.bat` on Windows or `run.sh` on Linux/Mac)
2. The server will stop and create `eula.txt`
3. Open `eula.txt` and change `eula=false` to `eula=true`
4. Save the file
5. Run the server again - it will generate the world
6. After the world generates, verify your datapacks are properly loaded in `world/datapacks/`

### 5.4: Server Properties Configuration

Edit `server.properties` with these recommended settings for SimplyFellas:

```properties
allow-flight=true
difficulty=hard
motd=SimplyFellas
spawn-protection=0
simulation-distance=6
view-distance=8
```

#### Key Settings Explained

- **`allow-flight=true`**: Allows flight (essential for Creative mode and mods that add flight)
- **`difficulty=hard`**: Recommended difficulty for SimplyFellas gameplay balance
- **`motd=SimplyFellas`**: Message displayed in server browser (customize as desired)
- **`spawn-protection=0`**: Disables spawn protection (adjust if you want spawn protection)
- **`simulation-distance=6`**: Controls how far entities/block updates are processed (lower = better performance)
- **`view-distance=8`**: Controls how far chunks are sent to players (balance between performance and experience)

#### Additional Recommended Settings

You may also want to configure:
- **`max-players`**: Maximum concurrent players (default: 20)
- **`online-mode`**: Set to `false` for offline mode servers (default: `true` for official servers)
- **`server-port`**: Server port (default: 25565)
- **`enable-command-block`**: Set to `true` if you want command blocks enabled

---

## Step 6: Starting Your Server

### Initial Startup

1. Run the server startup script:
   - **Windows:** Double-click `run.bat` or run from command prompt
   - **Linux/Mac:** Run `./run.sh` or `bash run.sh`
2. Wait for the server to fully start (you'll see "Done" in the console)
3. Your server is now running!

### Server Management

- **Stop Server:** Type `stop` in the server console or press `Ctrl+C`
- **Save World:** Type `save-all` in console
- **View Players:** Type `list` in console
- **OP a Player:** Type `op <username>` in console

---

## Step 7: Updating Your Server

When SimplyFellas updates, you don't need to completely rebuild your server. Follow these steps:

### Update Process

1. **Check Changelogs**: Review the SimplyFellas changelogs for version-specific changes
2. **Backup Your Server**: Always backup your world, configs, and mods before updating
3. **Update Modpack Files**: Copy new mods, configs, and datapacks from the updated modpack
4. **Check for New Client-Side Mods**: Review the client-side mod list for any additions
5. **Update NeoForge** (if required): If the modpack updates NeoForge version, repeat Step 1
6. **Test Before Going Live**: Test the server with a backup world first

### What to Update

- **Mods**: Replace mod JAR files in `mods/` folder
- **Configs**: Compare and merge configuration changes (some may be player-specific)
- **Datapacks**: Update datapacks in `world/datapacks/`
- **Server JAR**: Update NeoForge server files if version changed

**Important:** Always read the changelog notes, as some updates may require specific migration steps or have breaking changes.

---

## Troubleshooting

### Common Issues

#### Server Won't Start

- **Check Java Version**: Ensure you're using Java 21
- **Check Memory**: Verify `-Xmx` in JVM args doesn't exceed available RAM
- **Check Logs**: Review `logs/latest.log` for error messages
- **Remove Client Mods**: Double-check that all client-side mods are removed

#### World Generation Errors

- **Check Datapacks**: Ensure datapacks are in `world/datapacks/`, not the root folder
- **Verify Mods**: Ensure all server-side mods are present and correct versions
- **Check Configs**: Some config errors can cause world generation issues

#### Performance Issues

- **Lower View Distance**: Reduce `view-distance` in `server.properties`
- **Lower Simulation Distance**: Reduce `simulation-distance` in `server.properties`
- **Increase Memory**: If you have available RAM, increase `-Xmx` value
- **Check for Lag Sources**: Use `/forge entity list` to find entity-heavy areas

#### Players Can't Connect

- **Check Firewall**: Ensure port 25565 (or your custom port) is open. You may need to port forward or check your port forward status.
- **Check Online Mode**: Verify `online-mode` setting matches your server type
- **Check Whitelist**: If whitelist is enabled, add players with `/whitelist add <username>`
- **Check Server Status**: Verify server is actually running and not crashed

---

## Server Hosting Options

### Self-Hosting

Hosting on your own machine:
- **Pros**: No monthly fees, direct access
- **Cons**: Requires stable internet, your PC must stay on, exposes your IP

### Dedicated Server Hosting

Using a hosting service:
- **Pros**: 24/7 uptime, better performance, DDoS protection, managed backups
- **Recommended Providers**: 
  - [Wabbanode](https://wabbanode.com/affiliate/simplyfellas) - Official SimplyFellas partner (use code **SMPFELLAS** for 25% off)

---

## Additional Resources

### Getting Help

- **[SimplyFellas Discord](https://discord.gg/nVNdu9krp8)** - Community support and server discussions
- **[CurseForge Page](https://www.curseforge.com/minecraft/modpacks/simplyfellas)** - Modpack information and updates
- **Wiki Pages** - See related guides below

### Related Guides

- **[Getting Started Guide](Getting-Started)** - Learn the basics of SimplyFellas
- **[Wiki Homepage](Wiki-Homepage)** - Complete wiki index
- **[Guides Homepage](Guides-Homepage)** - All available guides

---

## Quick Reference Checklist

Use this checklist when setting up your server:

- [ ] Downloaded and installed NeoForge 21.1.217 (or current version)
- [ ] Copied `mods`, `config`, and `datapacks` folders from SimplyFellas
- [ ] Removed all client-side mods from server's `mods` folder
- [ ] Moved datapacks to `world/datapacks/` (after world generation)
- [ ] Configured `user_jvm_args.txt` with appropriate memory settings
- [ ] Accepted EULA (`eula.txt`)
- [ ] Configured `server.properties` with recommended settings
- [ ] Tested server startup and world generation
- [ ] (Optional) Added BlueMap or other server enhancements
- [ ] Configured port forwarding (if hosting remotely)
- [ ] Tested player connections

---

## Server Specifications Recommendations

### Small Server (2-5 players)
- **RAM**: 8GB total, 6GB allocated
- **CPU**: 4+ cores, 3.0GHz+
- **Storage**: 20GB SSD
- **Network**: 10Mbps upload

### Medium Server (6-15 players)
- **RAM**: 16GB total, 10-12GB allocated
- **CPU**: 6+ cores, 3.5GHz+
- **Storage**: 50GB SSD
- **Network**: 50Mbps upload

### Large Server (16+ players)
- **RAM**: 32GB+ total, 16GB+ allocated
- **CPU**: 8+ cores, 4.0GHz+
- **Storage**: 100GB+ SSD
- **Network**: 100Mbps+ upload

---

**Congratulations!** You now have a fully configured SimplyFellas server. Enjoy playing with friends and exploring all the modpack has to offer!

</div>
