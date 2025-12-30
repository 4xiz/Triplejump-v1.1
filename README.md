# Triplejump

A Minecraft 1.16.5 Spigot plugin that adds a special Triple Jump Pearl item.

## Features

- **Triple Jump Pearl**: A custom ender pearl with a unique triple teleportation pattern
  - **1st jump**: Right diagonal upward (3 blocks right, 5 blocks up)
  - **2nd jump**: Left diagonal upward (3 blocks left, 5 blocks up)
  - **3rd jump**: Straight upward (5 blocks up)
- Smooth teleportation with 0.2 second intervals between jumps
- Enderman teleport sound and portal particle effects
- Total vertical distance: 15 blocks

## Installation

1. Download `Triplejump-1.0.0.jar`
2. Place the JAR file in your server's `plugins` folder
3. Restart your server

## Commands

### `/givejumppearl [player] [amount]`
Give Triple Jump Pearl to a player.

**Examples:**
- `/givejumppearl` - Give 1 pearl to yourself
- `/givejumppearl Steve 10` - Give 10 pearls to Steve
- `/givejumppearl Alex 64` - Give 64 pearls to Alex

## Permissions

- `triplejump.give` - Permission to use the /givejumppearl command (default: op)
- `triplejump.use` - Permission to use Triple Jump Pearls (default: true)

## Item Information

**Name:** §bTriple Jump Pearl  
**Type:** Ender Pearl  
**Lore:**
```
§7Right-click to teleport
§7upward 3 times!

§8Created by 4xiz
```

## Usage

1. Obtain a Triple Jump Pearl using `/givejumppearl`
2. Hold the Triple Jump Pearl in your hand
3. Right-click (use item)
4. You will teleport upward 3 times automatically!

## Technical Details

- **Minecraft Version:** 1.16.5
- **API:** Spigot API 1.16.5-R0.1-SNAPSHOT
- **Build Tool:** Maven
- **Java Version:** 1.8+

## Building from Source

```bash
git clone <repository-url>
cd TriplejumpPlugin
mvn clean package
```

The compiled JAR will be in the `target` folder.

## Author

**4xiz**

## License

This plugin is created for the Smash no Smash server.

## Version History

### 1.0.0 (2025-12-30)
- Initial release
- Triple Jump Pearl functionality
- Command system
- Permission system
