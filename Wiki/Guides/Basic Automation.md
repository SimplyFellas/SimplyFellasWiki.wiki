<link rel="stylesheet" href="Styles/Stylesheet.css">

<div class="wiki-content">

<a href="Guides Homepage" class="nav-back">← Back to Guides</a>

# Basic Automation

Learn the fundamentals of Create automation - from your first power source to building your first automated systems and mob farms.

---

## Overview

Create is the core automation mod in SimplyFellas. This comprehensive guide teaches you the essential concepts of Create: generating rotational power, understanding stress and RPM, connecting machines, and building your first automated systems. Master these fundamentals before moving to advanced automation.

---

## Prerequisites

Before starting this guide, you should:

- Have completed the [Getting Started](Getting-Started) guide
- Have basic resources: wood, stone, iron, andesite alloy
- Understand basic Minecraft mechanics (crafting, placing blocks)
- Be familiar with JEI/EMI for viewing recipes (press `R` on items)

---

## Understanding Create's Power System

### Rotational Power Fundamentals

Create uses a two-part power system that every machine requires:

**Stress (SU - Stress Units):**
- Measures power capacity/consumption
- Each generator produces a certain amount of stress
- Each machine consumes stress based on its operation
- Total stress from generators must exceed total consumption
- Think of it as "horsepower" - raw power capacity

**RPM (Rotations Per Minute):**
- Measures rotational speed
- Different machines operate best at different RPM ranges
- Too slow = inefficient or won't work
- Too fast = can cause problems or waste power
- RPM is consistent along a connected shaft network

**Key Rule:** Machines need BOTH sufficient stress AND appropriate RPM to function. A machine with enough stress but wrong RPM won't work properly.

### Power Generation Basics

**Waterwheel:**
- Produces 120 SU at 16 RPM (with full water flow)
- Most reliable early-game generator
- Requires water flowing across the wheel blades
- Multiple waterwheels can be connected for more stress
- Recipe: 8 planks, 1 andesite alloy, 1 shaft

**Windmill:**
- Produces variable stress based on sail count
- Basic windmill: 16 RPM, 8 SU per sail
- Free power source (no fuel needed)
- Requires open space above (obstructions reduce efficiency)
- Variable output (wind strength affects performance)
- Recipe: 6 planks, 1 shaft, 4 sails

**Hand Crank:**
- Produces 32 SU at 16 RPM
- Requires manual clicking to generate power
- Useful for testing small setups
- Not suitable for automation
- Recipe: 1 andesite alloy, 1 shaft

### Power Transmission

**Shafts:**
- Basic power transmission block
- Transfers both stress and RPM unchanged
- Can be rotated in 4 directions (north, south, east, west)
- Connect directly to generators and machines

**Cogwheels:**
- Transfers power at 90-degree angles
- Also used to create gear ratios (more on this later)
- Small cogwheels connect at right angles
- Large cogwheels are used for speed changes

**Gearboxes:**
- Changes RPM while maintaining stress
- Essential for matching machine requirements
- Ratio determines speed change (1:2, 1:4, etc.)
- Input RPM × ratio = Output RPM

---

## Your First Power Source: Waterwheel Setup

### Building a Waterwheel

1. **Craft the Components:**
   - 1 Waterwheel (check JEI: `R` on waterwheel)
   - At least 2 shafts
   - Source blocks of water (bucket or water source)

2. **Place the Waterwheel:**
   - Place waterwheel vertically (like a water wheel)
   - Note which direction the blades face

3. **Add Water Flow:**
   - Place water source blocks above the wheel
   - Water must flow across the wheel blades
   - Maximum efficiency requires water flowing on both sides
   - You can create a simple setup: water source → flowing water → wheel → flowing water → drain

4. **Connect Power Output:**
   - Attach a shaft to the center of the waterwheel
   - The shaft extends power from the wheel
   - Add more shafts to extend the power line
   - Connect to machines or gearboxes as needed

**Pro Tip:** For maximum efficiency, create water flow on both sides of the wheel. A simple 3-block setup: water source → wheel → water source creates flow on both sides.

---

## Your First Machine: Millstone

The millstone is perfect for learning Create automation. It grinds items into different forms (wheat → flour, cobblestone → gravel, etc.).

### Basic Millstone Setup

1. **Craft a Millstone:**
   - Check JEI for exact recipe (typically: andesite, iron, planks)
   - Place the millstone where you want it

2. **Connect Power:**
   - Attach a shaft to the millstone's side
   - Connect the shaft to your waterwheel or other power source
   - The millstone needs at least 32 SU and 32 RPM to operate

3. **Using the Millstone:**
   - Place items in the top of the millstone
   - Collect processed items from the bottom
   - Right-click the top to place items manually
   - Right-click the bottom to collect output

4. **Automating with Funnels:**
   - Place a **Funnel** on top of the millstone (item input)
   - Place a **Funnel** below the millstone (item output)
   - Connect chests or other storage to funnels
   - Items automatically flow: Chest → Top Funnel → Millstone → Bottom Funnel → Output Chest

**Common Millstone Recipes:**
- Wheat → Flour
- Cobblestone → Gravel → Sand → Clay
- Ores → Crushed ores (better processing)
- Many food items can be ground

---

## Item Transport: Funnels and Chutes

### Funnels

Funnels are essential for automating item flow between containers and machines.

**Basic Function:**
- Pull items from inventories above/behind them
- Push items into inventories below/in front of them
- Can be filtered to only accept specific items
- Can be set to different modes (active/passive)

**Funnel Setup:**
1. Place funnel on machine/chest
2. Right-click to open interface
3. Set filter if needed (whitelist/blacklist)
4. Items automatically transfer based on direction

**Funnel Directions:**
- **Top of block:** Pulls from above, outputs down
- **Bottom of block:** Pulls from behind, outputs down
- **Side of block:** Pulls from behind, outputs forward

### Chutes

Chutes transport items vertically and can redirect flow.

**Basic Function:**
- Items fall through chutes
- Can be angled to change direction
- Useful for vertical item transport
- Items move by gravity, no power needed

**Chute Setup:**
- Place chutes in a vertical line
- Items fall through automatically
- Can use angled chutes for horizontal transport
- Combine with funnels for precise control

---

## Common Early-Game Automation Projects

### Automated Ore Processing

**Setup:**
1. Place **Crushing Wheels** (requires 2 wheels facing each other)
2. Connect power (64 SU, 32 RPM minimum)
3. Add input funnel above with chest
4. Add output funnel below with collection chest
5. Ores automatically flow: Chest → Funnel → Crushing Wheels → Funnel → Output

**Benefits:**
- Crushed ores give better yields when smelted
- Some ores produce byproducts (e.g., iron ore → crushed iron + crushed gold)
- Fully automated processing

### Automated Tree Processing

**Setup:**
1. Build **Mechanical Saw** setup
2. Power the saw (requires stress and RPM)
3. Input: Logs via funnel
4. Output: Planks via funnel to chest
5. Optionally: automate log collection from tree farm

**Mechanical Saw Details:**
- Processes logs into planks automatically
- Can process stacks efficiently
- Much faster than manual crafting

### Automated Mob Farm

One of the most useful early-game automation projects. Here's how to build it:

**Spawner Setup:**

1. **Obtain a Spawner:**
   - **Apothic Spawners method:** Use Silk Touch enchantment on a pickaxe to break and collect the spawner
   - **Carry On method:** Crouch and right-click spawner with both hands empty to pick it up
   - Both methods work - choose whichever you prefer or have available

2. **Place Your Spawner:**
   - Place spawner where you want your farm
   - Right-click spawner with a mob egg to change spawner type
   - Build a spawning area around the spawner

3. **Create the Drop Shaft:**
   - Build a drop shaft below the spawner (at least 23 blocks for fall damage kills)
   - Use water to push mobs into the drop shaft
   - Mobs fall down the shaft

4. **Automated Killing System:**
   - At the bottom of the drop, create a water stream
   - Place **Mechanical Drills** in the water stream (powered)
   - Mobs are pushed into the drills and killed automatically
   - Drills damage entities they contact
   - Collect drops with hoppers or funnels below

5. **Collection System:**
   - Place hoppers or funnels below the drills
   - Collect drops into chests
   - Optionally sort items with filters

**Mob Farm Tips:**
- Spawners need players within 16 blocks to activate
- Dark the spawning area completely
- Water streams push mobs efficiently
- Mechanical drills at bottom kill mobs automatically
- XP orbs collect at the bottom (no hoppers needed for XP)

**Power Requirements:**
- Mechanical drills need power (check exact SU/RPM in JEI)
- Connect via shafts from your power source
- Ensure adequate stress capacity

### Cobblestone Generator

**Setup:**
1. Create a cobblestone generator (water + lava source meeting)
2. Place **Mechanical Drill** above the generator spot
3. Power the drill (requires stress and RPM)
4. Drill automatically breaks cobblestone as it generates
5. Add funnel below to collect cobblestone
6. Route to storage or processing

**Benefits:**
- Infinite cobblestone for building
- Can be scaled up with multiple generators
- Fully automated resource generation

---

## Understanding Stress Capacity and RPM Requirements

### Checking Machine Requirements

**In-Game Display:**
- Shift-right-click machines with empty hand to see stress/RPM requirements
- Stress indicator shows current usage vs. capacity
- RPM display shows current rotation speed

**Common Early-Game Requirements:**
- Millstone: 32 SU, 32 RPM minimum
- Crushing Wheels: 64 SU, 32 RPM minimum (for pair)
- Mechanical Saw: 32 SU, 16 RPM minimum
- Mechanical Drill: 32 SU, 16 RPM minimum

### Scaling Power Generation

**Adding More Generators:**
- Connect multiple waterwheels on the same shaft network
- Stress adds together (2 waterwheels = 240 SU total)
- RPM remains constant along network (all at 16 RPM)

**Using Gearboxes for Speed:**
- Place gearbox between power source and machine
- Configure gearbox ratio (right-click)
- Adjusts RPM while maintaining stress
- Example: 16 RPM input → 1:2 gearbox → 32 RPM output

---

## Common Mistakes and Solutions

### "My Machine Won't Work"

**Check These:**
1. **Power Connection:** Is the shaft actually connected? Look for the rotation animation
2. **Stress Capacity:** Check if you have enough SU. Add more generators if needed
3. **RPM Requirements:** Check if machine needs different RPM. Use gearbox to adjust
4. **Direction:** Some machines have specific input/output sides. Check with `W` key (Jade)

### "Items Aren't Moving Through Funnels"

**Troubleshooting:**
1. **Funnel Direction:** Make sure funnel is facing correct direction
2. **Filter Settings:** Check if funnel has item filter blocking items
3. **Inventory Full:** Ensure output inventory has space
4. **Funnel Mode:** Right-click funnel, check if it's set to correct mode

### "My Waterwheel Isn't Producing Power"

**Solutions:**
1. **Water Flow:** Ensure water is actually flowing across wheel blades
2. **Shaft Connection:** Shaft must connect to center of wheel
3. **Obstructions:** Check for blocks blocking wheel rotation
4. **Visual Check:** Wheel should be visibly rotating when working

---

## Next Steps

After mastering these basics:

1. **Expand Your Power:** Build multiple waterwheels or upgrade to windmills
2. **Automate More:** Set up multiple automated systems
3. **Learn Advanced Concepts:** Move to [Advanced Mechanics](Advanced-Mechanics) for contraptions, trains, and complex systems
4. **Optimize:** Improve efficiency and scale up production

---

## Related Guides

- **[Getting Started](Getting-Started)** - If you haven't completed this yet
- **[Advanced Mechanics](Advanced-Mechanics)** - Complex contraptions and trains
- **[Power Generation & Management](Power-Generation-&-Management)** - Advanced power systems
- **[Create Guide](Create)** - Complete Create mod information

</div>
