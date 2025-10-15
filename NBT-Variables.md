| Contents |
| --- |
| [Overview](https://github.com/northwesttrees-gaming/CCTVCraftUtility/wiki/NBT-Variables#overview) |
| [Block NBT](https://github.com/northwesttrees-gaming/CCTVCraftUtility/wiki/NBT-Variables#block-nbt)|
| [Item NBT](https://github.com/northwesttrees-gaming/CCTVCraftUtility/wiki/NBT-Variables#item-nbt)|

## Overview
| [Top](https://github.com/northwesttrees-gaming/CCTVCraftUtility/wiki/NBT-Variables#) |
| --- |

This page contains NBT names and the use of these variables for blocks.

## Block NBT
| [Top](https://github.com/northwesttrees-gaming/CCTVCraftUtility/wiki/NBT-Variables#) |
| --- |

| Type | Name | Use | Required? | Method? |
| --- | --- | --- | --- | --- |
| INT | cctvcraftEnergyStorage | The blocks storage for CCE | Yes | Manual, Block Added/Placed |
| INT | cctvcraftMaxEnergyStorage | The maximum amount of CCE the block can store | Yes | Manual, Block Added/Placed |
| INT | cctvcraftMaxEnergySend | The maximum amount of CCE to send to other blocks | Yes | Manual, Block Added/Placed |
| INT | cctvcraftMaxEnergyReceive | The maximum amount of CCE to receive from other blocks | Yes | Manual, Block Added/Placed |
| INT | cctvcraftEnergyLossRate | The amount of energy the block looses each tick when sent | No | Manual, Block Added/Placed |
| BOOL | cctvcraftEnergySocketNorth | Controls which side the block can send/receive energy from | Yes | Manual, Block Added/Placed |
| BOOL | cctvcraftEnergySocketEast | Controls which side the block can send/receive energy from | Yes | Manual, Block Added/Placed |
| BOOL | cctvcraftEnergySocketSouth | Controls which side the block can send/receive energy from | Yes | Manual, Block Added/Placed |
| BOOL | cctvcraftEnergySocketWest | Controls which side the block can send/receive energy from | Yes | Manual, Block Added/Placed |
| BOOL | cctvcraftEnergySocketUp | Controls which side the block can send/receive energy from | Yes | Manual, Block Added/Placed |
| BOOL | cctvcraftEnergySocketDown | Controls which side the block can send/receive energy from | Yes | Manual, Block Added/Placed |
| BOOL | cctvcraftSentEnergyNorth | Prevents energy from being sent back to the same block in the same tick. | Yes | Automatic, Commands |
| BOOL | cctvcraftSentEnergyEast | Prevents energy from being sent back to the same block in the same tick. | Yes | Automatic, Commands |
| BOOL | cctvcraftSentEnergySouth | Prevents energy from being sent back to the same block in the same tick. | Yes | Automatic, Commands |
| BOOL | cctvcraftSentEnergyWest | Prevents energy from being sent back to the same block in the same tick. | Yes | Automatic, Commands |
| BOOL | cctvcraftSentEnergyUp | Prevents energy from being sent back to the same block in the same tick. | Yes | Automatic, Commands |
| BOOL | cctvcraftSentEnergyDown | Prevents energy from being sent back to the same block in the same tick. | Yes | Automatic, Commands |
| STR | cctvcraftEnergyGridClass | This groups blocks into grid classes for tired grids | Yes | Manual, Block Added/Placed |

## Item NBT
| [Top](https://github.com/northwesttrees-gaming/CCTVCraftUtility/wiki/NBT-Variables#) |
| --- |

| Type | Name | Use | Required? | Method? |
| --- | --- | --- | --- | --- |
| INT | cctvcraftEnergyStorage | The items storage for CCE | Yes | Manual, Item Crafting/Inventory Tick |
| INT | cctvcraftMaxEnergyStorage | The maximum amount of CCE the item can store | Yes | Manual, Item Crafting/Inventory Tick |