<link rel="stylesheet" href="Styles/Stylesheet.css">

<div class="wiki-content">

<a href="Wiki Homepage" class="nav-back">← Back to Wiki Home</a>

# Optimization

SimplyFellas includes various mods that optimize the performance of your game and enhance your technical experience. The pack is fully optimized from the ground up to provide smooth gameplay even with nearly 200 mods installed.

## About

Performance mods for memory optimization (FerriteCore, ModernFix), rendering (Sodium, ImmediatelyFast), and chunk management (C2ME, Smooth Chunk Save).

---

## Performance Tuning

**Memory:** Allocate 6-8GB minimum (8-10GB recommended). Don't exceed 75% of system RAM.

**Rendering:** Render distance 8-12 chunks. Lower entity distance if needed. Disable shaders for better FPS.

**Chunk Loading:** C2ME, Smooth Chunk Save, and Chunk Sending work automatically.

See [Wiki Homepage](Wiki-Homepage) for system requirements.

---

## Rendering Optimizations

**Sodium** - Major rendering optimization, improves FPS significantly.

<img src="Wiki/Optimization/Sodium.png" alt="Sodium" class="inline-image">

### Sodium Extra

Brings tons of additional settings to Sodium, allowing you to tweak your graphical settings even further. Provides advanced configuration options for fine-tuning your rendering performance.

### Reese's Sodium Options

Reworks the video settings menu with new tabs and a new layout! Provides a more organized and intuitive interface for managing your video settings, making it easier to configure your graphics options.

### Sodium Leaf Culling

This mod culls out (unrenders) leaves that you cannot see. Greatly improves performance due to leaves being transparent and often covering large areas.

### Sodium Shadowy Path Blocks

Reintroduces vanilla-like smooth lighting to non-full blocks such as dirt paths, improving visual quality while maintaining performance.

### Entity Culling

This mod culls out (unrenders) entities that you cannot see. Uses async path tracing to hide tiles/entities for better performance. Essential for maintaining good FPS when there are many entities nearby.

<img src="Wiki/Optimization/EntityCulling.png" alt="Entity Culling" class="inline-image">

### MoreCulling

Optimizes the culling system by improving how blocks, entities, and other renderable objects are handled when not visible. This mod works alongside other culling mods like Entity Culling to provide comprehensive performance improvements by reducing unnecessary rendering operations. The mod intelligently determines what should be rendered based on visibility, significantly improving FPS in areas with many objects.

### ImmediatelyFast

Optimizes Minecraft's immediate rendering mode, which is used for various UI elements and special rendering operations. This mod improves the performance of all immediate rendering implementations, providing noticeable FPS improvements especially in areas with many GUI elements or special rendering effects. The optimizations are automatic and require no configuration.

### Colorwheel & Colorwheel Patcher

Colorwheel optimizes Iris shader performance when used with Create by improving compatibility with Flywheel, Create's rendering backend. Colorwheel Patcher automatically patches shader packs to ensure they work correctly with Flywheel and Create contraptions. Together, these mods allow you to use shaders with Create without performance issues or rendering conflicts.

<img src="Wiki/Optimization/CreateFPS.png" alt="Create Better FPS" class="inline-image">
<img src="Wiki/Optimization/CreateShaders.png" alt="Create Shaders" class="inline-image">
<img src="Wiki/Optimization/CreateShaders2.png" alt="Create Shaders 2" class="inline-image">

---

## Create-Specific Optimizations

**Create: Better FPS** - Improves FPS with Create + shaders.

**Create: Smart Bounds** - Optimizes Create block rendering.

<img src="Wiki/Optimization/SmartBounds.png" alt="Create Smart Bounds" class="inline-image">

---

## Memory Optimizations

**FerriteCore** - Major memory optimization.

**ModernFix** - Reduces memory usage, fixes vanilla bugs.

**Fix GPU Memory Leak** - Fixes GPU memory leaks.

---

## Chunk & World Optimization

### Concurrent Chunk Management (C2ME)

This mod improves the chunk performance of Minecraft by better threading and scaling the workload of vanilla chunk generation. Dramatically improves world generation and chunk loading performance.

<img src="Wiki/Optimization/C2ME.png" alt="C2ME" class="inline-image">

### Smooth Chunk Save

Saves chunks continuously over time, reducing server lag from saving too many chunks at once. Prevents lag spikes from chunk saving operations.

### Chunk Sending

This mod optimizes the chunk sending packets through sorting and distribution over time. Improves multiplayer performance by optimizing how chunks are sent to clients.

---

## AI & Physics Optimizations

**AI Improvements** - Optimizes mob AI performance.

**Lithium** - Optimizes physics, AI, block ticking.

---

## Network Optimizations

### Krypton FNP

Optimizes the entire Minecraft networking stack. Implements RecastLib and optimizes client/server networking. Essential for smooth multiplayer performance.

<img src="Wiki/Optimization/Krypton.png" alt="Krypton" class="inline-image">

### Disconnect Packet Fix

Fixes the "error sending packet clientbound" error that frequently spams the console on Vanilla 1.21.1. Prevents console spam and potential connection issues.

### Fast IP Ping

Faster IP lookup and connection time to servers. Optimizes the server connection process, reducing the time it takes to connect to multiplayer servers.

---

## Quality of Life Optimizations

### Fast Boot

This mod decreases the amount of time it takes to boot the game by delaying data conversion and processing. Significantly reduces startup time.

### Cubes Without Borders

This mod allows your game to run in an optimized borderless fullscreen mode. Provides better performance than windowed mode while maintaining the convenience of alt-tabbing.

### NoChatReports

Makes the chat unreportable which removes Microsoft's ability to track and moderate you. Also provides a small performance benefit by reducing chat processing overhead.

<img src="Wiki/Optimization/NoChatReports.png" alt="NoChatReports" class="inline-image">

### Too Fast

Removes the console log spam about players moving too fast. Prevents console spam that can impact performance.

---

## Crafting & Furnace Optimizations

### FastWorkbench

Optimizes the logic behind the workbench crafting and recipes. Significantly improves crafting performance, especially when dealing with complex recipes or frequent crafting operations.

### FastFurnace

Optimizes the logic behind the furnace smelting. Reduces processing overhead for furnaces, improving performance when smelting large quantities of items.

### Client Crafting

No longer waits for a server response while crafting and syncs response at the end. Improves crafting responsiveness by handling crafting on the client side, reducing lag when crafting items.

---

## Entity & Rendering Optimizations

### Does it Tick?

Speeds up the server by allocating less resources to further away objects and entities. Optimizes entity ticking by reducing processing for distant entities, improving server performance especially in large worlds.

### Fast Paintings

Optimizes painting rendering by converting them to a more efficient block-based system. This significantly improves performance when many paintings are present in your world, as the new rendering method is much more efficient than the default entity-based paintings. The visual appearance remains the same, but performance is dramatically improved.

### Fast Item Frames

Improves item frame performance while adding the ability to dye item frames for customization. The mod optimizes how item frames are rendered, providing better performance when many item frames are present. Additionally, you can now dye item frames to match your build's color scheme, combining performance improvements with aesthetic enhancements.

---

## Configuration Optimizations

### Your Options Shall Be Respected

Automatically configures optimal video and game settings for first-time SimplyFellas players by replacing the default options.txt with pre-configured settings. If you already have an existing options.txt file, the mod preserves your current settings. This ensures new players get the best performance settings out of the box while respecting the preferences of returning players.

---


<img src="Wiki/Optimization/FPSExample.png" alt="FPS Performance Example" class="inline-image">

---

## Image Gallery

<div class="image-gallery">
    <div class="gallery-item">
        <img src="Wiki/Optimization/C2ME.png" alt="C2ME">
    </div>
    <div class="gallery-item">
        <img src="Wiki/Optimization/CreateFPS.png" alt="Create Better FPS">
    </div>
    <div class="gallery-item">
        <img src="Wiki/Optimization/CreateShaders.png" alt="Create Shaders">
    </div>
    <div class="gallery-item">
        <img src="Wiki/Optimization/CreateShaders2.png" alt="Create Shaders 2">
    </div>
    <div class="gallery-item">
        <img src="Wiki/Optimization/EntityCulling.png" alt="Entity Culling">
    </div>
    <div class="gallery-item">
        <img src="Wiki/Optimization/FPSExample.png" alt="FPS Example">
    </div>
    <div class="gallery-item">
        <img src="Wiki/Optimization/Krypton.png" alt="Krypton">
    </div>
    <div class="gallery-item">
        <img src="Wiki/Optimization/NoChatReports.png" alt="NoChatReports">
    </div>
    <div class="gallery-item">
        <img src="Wiki/Optimization/SmartBounds.png" alt="Smart Bounds">
    </div>
    <div class="gallery-item">
        <img src="Wiki/Optimization/Sodium.png" alt="Sodium">
    </div>
</div>

---

<div class="credits-section">

## Credits & Attributions

### Authors

* **AI Improvements**: [QueenOfMissiles](https://curseforge.com/members/queenofmissiles)
* **Cubes Without Borders**: [Kira_NT](hhttps://curseforge.com/members/kira_nt)
* **Smooth Chunk Save / Chunk Sending / Fix GPU Memory Leak / Client Crafting**: [someaddon](https://curseforge.com/members/someaddon)
* **Concurrent Chunk Management (C2ME)**: [ishlandmc](https://curseforge.com/members/ishlandmc)
* **Create: Better FPS**: [moepus](https://curseforge.com/members/moepus)
* **Create: Smart Bounds**: [LiukRast](https://curseforge.com/members/liukrast)
* **Disconnect Packet Fix**: [ascpixi](https://curseforge.com/members/ascpixi)
* **Entity Culling**: [tr7zw](https://curseforge.com/members/tr7zw)
* **MoreCulling**: [FX_PR0CESS](https://curseforge.com/members/fx_pr0cess)
* **Fast Boot**: [dnlayu](https://curseforge.com/members/dnlayu)
* **FerriteCore**: [malte0811](https://curseforge.com/members/malte0811)
* **ImmediatelyFast**: [RalphiMC](https://curseforge.com/members/raphimc)
* **Krypton FNP**: [04find](https://curseforge.com/members/04find)
* **Lithium / Sodium**: [JellySquid](https://curseforge.com/members/jellysquid)
* **Sodium Extra / Reese's Sodium Options**: [FlashyReese](https://curseforge.com/members/flashyreese)
* **Sodium Leaf Culling / Does it Tick? / Easy Disenchanting / Immersive Armor HUD**: [Txni](https://curseforge.com/members/txni)
* **Sodium Shadowy Path Blocks**: [Rynnavinx](https://curseforge.com/members/rynnavinx)
* **Colorwheel & Colorwheel Patcher**: [djefrey](https://curseforge.com/members/djefrey)
* **ModernFix**: [embeddedt](https://curseforge.com/members/embeddedt)
* **NoChatReports**: [Aizistral](https://curseforge.com/members/aizistral)
* **Too Fast**: [Noobanidus](https://curseforge.com/members/noobanidus)
* **FastWorkbench / FastFurnace**: [Shadows_of_Fire](https://curseforge.com/members/shadows_of_fire)
* **Fast Paintings**: [MehVahdJukaar](https://curseforge.com/members/mehvahdjukaar)
* **Fast Item Frames**: [Fuzs](https://curseforge.com/members/fuzs)
* **Fast IP Ping**: [Fallen_Breath](https://curseforge.com/members/fallen_breath)
* **Your Options Shall Be Respected**: [shedaniel](https://curseforge.com/members/shedaniel)

### Mods

#### Rendering Optimizations
* [Sodium](https://curseforge.com/minecraft/mc-mods/sodium) - Most compatible rendering optimization mod which greatly improves frame rates and micro-stutter
* [Sodium Extra](https://curseforge.com/minecraft/mc-mods/sodium-extra) - Brings tons of additional settings to Sodium, allowing you to tweak your graphical settings even further
* [Reese's Sodium Options](https://curseforge.com/minecraft/mc-mods/reeses-sodium-options) - Reworks the video settings menu with new tabs and a new layout!
* [Sodium Leaf Culling](https://curseforge.com/minecraft/mc-mods/sodium-leaf-culling) - Culls out (unrenders) leaves that you cannot see, greatly improving performance
* [Sodium Shadowy Path Blocks](https://curseforge.com/minecraft/mc-mods/sodium-shadowy-path-blocks) - Reintroduces vanilla-like smooth lighting to non-full blocks such as dirt paths
* [Entity Culling](https://curseforge.com/minecraft/mc-mods/entityculling) - Culls out (unrenders) entities that you cannot see using async path tracing
* [MoreCulling](https://curseforge.com/minecraft/mc-mods/moreculling) - Changes how multiple types of culling are handled in order to improve performance
* [ImmediatelyFast](https://curseforge.com/minecraft/mc-mods/immediatelyfast) - Speeds up the immediate rendering mode in Minecraft
* [Colorwheel](https://curseforge.com/minecraft/mc-mods/colorwheel) - Optimizes Iris shaders with Flywheel (Create's backend mod)
* [Colorwheel Patcher](https://curseforge.com/minecraft/mc-mods/colorwheel-patcher) - Patches various shader packs to work with Flywheel

#### Create-Specific Optimizations
* [Create: Better FPS](https://curseforge.com/minecraft/mc-mods/create-better-fps) - Improves your FPS with Create while using shader packs
* [Create: Smart Bounds](https://curseforge.com/minecraft/mc-mods/create-smart-bounds) - Improves the Create mod's entity render bounds, providing better performance while rendering multiple contraptions

#### Memory Optimizations
* [FerriteCore](https://curseforge.com/minecraft/mc-mods/ferritecore) - Optimizes memory usage by a ton, useful for both client/server installations
* [ModernFix](https://curseforge.com/minecraft/mc-mods/modernfix) - Reduces memory usage and fixes many vanilla Minecraft bugs
* [Fix GPU Memory Leak](https://curseforge.com/minecraft/mc-mods/fix-gpu-memory-leak) - Fixes memory leaks on the client such as GL_OUT_OF_MEMORY, GL_FRAMEBUFFER_INCOMPLETE_ATTACHMENT, and GL_INVALID_FRAMEBUFFER_OPERATION

#### Chunk & World Optimization
* [Concurrent Chunk Management (C2ME)](https://curseforge.com/minecraft/mc-mods/c2me) - Improves the chunk performance of Minecraft by better threading and scaling the workload of vanilla chunk generation
* [Smooth Chunk Save](https://curseforge.com/minecraft/mc-mods/smooth-chunk-save) - Saves chunks continuously over time, reducing server lag from saving too many chunks at once
* [Chunk Sending](https://curseforge.com/minecraft/mc-mods/chunk-sending-forge-fabric) - Optimizes the chunk sending packets through sorting and distribution over time

#### AI & Physics Optimizations
* [AI Improvements](https://curseforge.com/minecraft/mc-mods/ai-improvements) - Upgrades the logic of AI in favor of low-level modifications that provide extra performance
* [Lithium](https://curseforge.com/minecraft/mc-mods/lithium) - Improves a number of systems such as physics, AI, block ticking, etc. without changing the behavior of the game

#### Network Optimizations
* [Krypton FNP](https://curseforge.com/minecraft/mc-mods/krypton-fnp) - Optimizes the entire Minecraft networking stack, implements RecastLib and optimizes client/server networking
* [Disconnect Packet Fix](https://curseforge.com/minecraft/mc-mods/disconnect-packet-fix) - Fixes the "error sending packet clientbound" error that frequently spams the console on Vanilla 1.21.1
* [Fast IP Ping](https://curseforge.com/minecraft/mc-mods/fast-ip-ping) - Faster IP lookup and connection time to servers

#### Crafting & Furnace Optimizations
* [FastWorkbench](https://curseforge.com/minecraft/mc-mods/fastworkbench) - Optimizes the logic behind the workbench crafting and recipes
* [FastFurnace](https://curseforge.com/minecraft/mc-mods/fastfurnace) - Optimizes the logic behind the furnace smelting
* [Client Crafting](https://curseforge.com/minecraft/mc-mods/client-crafting) - No longer waits for a server response while crafting and syncs response at the end

#### Entity & Rendering Optimizations
* [Does it Tick?](https://curseforge.com/minecraft/mc-mods/does-it-tick) - Speeds up the server by allocating less resources to further away objects and entities
* [Fast Paintings](https://curseforge.com/minecraft/mc-mods/fast-paintings) - Optimizes paintings by making them blocks
* [Fast Item Frames](https://curseforge.com/minecraft/mc-mods/fast-item-frames) - Allows you to dye item frames and also enhances their performance

#### Quality of Life Optimizations
* [Fast Boot](https://curseforge.com/minecraft/mc-mods/fastboot) - Decreases the amount of time it takes to boot the game by delaying data conversion and processing
* [Cubes Without Borders](https://curseforge.com/minecraft/mc-mods/cubes-without-borders) - Allows your game to run in an optimized borderless fullscreen mode
* [NoChatReports](https://curseforge.com/minecraft/mc-mods/no-chat-reports) - Makes the chat unreportable which removes Microsoft's ability to track and moderate you
* [Too Fast](https://curseforge.com/minecraft/mc-mods/too-fast) - Removes the console log spam about players moving too fast
* [Your Options Shall Be Respected](https://curseforge.com/minecraft/mc-mods/yosbr) - Replaces the default options.txt with preloaded configuration for first time pack installers! Keeps all settings if your options.txt is already detected

</div>

</div>
