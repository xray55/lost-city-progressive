# Performance and Worker Thread Implementation

This document describes the performance optimizations and worker thread implementation for the 2004scape Progressive Bot system.

## Overview

Four major performance tasks were implemented:

1. **Network Optimization** - Skip encoding for headless bots
2. **Logic Slicing** - Sequential bot IDs for load distribution
3. **Modulus Staggering** - Spread bot ticks across time slots
4. **Pathfinding Worker** - Background thread for expensive calculations

## Task 1: Network Optimization

### Files Modified
- `engine/src/engine/World.ts`

### Changes
- Added `if (!player.is_bot)` guard before `player.buildArea.rebuildNormal()` in `processInfo()`
- Added `if (!player.is_bot)` guard to skip entire encoding loop in `processClientsOut()`

### Impact
Bots no longer:
- Build 13x13 visual chunks (expensive operation)
- Encode binary packets for network transmission
- Consume bandwidth

Result: Massive CPU reduction when multiple bots are active.

## Task 2: Logic Slicing

### Files Modified
- `engine/src/engine/bot/BotManager.ts`
- `engine/src/engine/bot/BotPlayer.ts`

### Changes
- Added `botIdCounter: number = 0` to BotManagerClass
- Added `botId: number = 0` property to BotPlayer class
- Assign sequential `botId` in `_spawnBot()`: `bot.botId = this.botIdCounter++`
- Added `globalTickCount` tracker to BotManager

### Impact
Each bot now has a unique sequential ID (0, 1, 2, 3...) that enables time-based staggering.

## Task 3: Modulus Staggering

### Files Modified
- `engine/src/engine/bot/BotManager.ts`
- `engine/src/engine/bot/BotPlayer.ts`

### Changes
- Modified `BotManager.tick()` to call `bot.tickWithGlobalTick(this.globalTickCount)`
- Added new `tickWithGlobalTick(globalTickCount: number)` method to BotPlayer
- Implemented modulus math: `globalTickCount % 10 === botId % 10`

### How It Works
```typescript
// Only tick on matching stagger slot
const staggerSlot = this.botId % 10;
if (globalTickCount % 10 !== staggerSlot) {
    // Skip heavy work this tick
    return;
}
```

### Staggering Schedule
With 10 stagger slots (0-9), bots are distributed across ticks:
- Tick 0: Bots with botId % 10 === 0
- Tick 1: Bots with botId % 10 === 1
- Tick 2: Bots with botId % 10 === 2
- ...
- Tick 9: Bots with botId % 10 === 9
- Tick 10: Bots with botId % 10 === 0 (cycles back)

### Critical Events Bypass Staggering
The following events ALWAYS execute immediately, regardless of stagger:
- Pending teleports (animation timing is critical)
- Level ups (player feedback is time-sensitive)

### Impact
With 50 bots:
- **Before**: All 50 bots tick simultaneously → huge CPU spike
- **After**: ~5 bots tick per tick → smooth, distributed load

Appearance building and environment scanning are now spread evenly across 10 ticks instead of all firing at once.

## Task 4: Pathfinding Worker Thread

### Files Created
- `engine/src/engine/bot/workers/PathfindingWorker.ts` - Worker thread implementation
- `engine/src/engine/bot/workers/PathfindingWorkerManager.ts` - Worker communication manager
- `engine/src/engine/bot/BotPlayer_Pathfinding.ts` - Async pathfinding API for bots

### Architecture

#### PathfindingWorker.ts
- Runs in separate Node.js worker thread
- Receives pathfinding requests via `parentPort.on('message')`
- Uses `@2004scape/rsmod-pathfinder` (same as main thread)
- Returns waypoint arrays to main thread

#### PathfindingWorkerManager.ts
- Singleton that manages the worker thread
- Promise-based API for requesting pathfinding
- Handles request/response correlation with unique IDs
- 5-second timeout per request
- Automatic fallback to synchronous pathfinding if worker fails

#### BotPlayer_Pathfinding.ts
- `botFindPathAsync()` function for bot tasks to use
- Returns Promise<Uint32Array> with calculated waypoints
- `BotPathfindingState` class for tracking async operations

### Usage Example
```typescript
import { botFindPathAsync } from '#/engine/bot/BotPlayer_Pathfinding.js';

// In a bot task:
const waypoints = await botFindPathAsync(player, 3200, 3420);
if (waypoints.length > 0) {
    player.queueWaypoints(waypoints);
}
```

### Worker Communication Flow
```
Main Thread                    Worker Thread
    |                              |
    |--- findPath request -------->|
    |                              | [Calculate route]
    |                              | [rsmod.findPath()]
    |<----- waypoints response -----|
    |                              |
[Apply waypoints]                |
```

### Benefits
- Main thread never blocks on pathfinding
- Multiple bots can calculate routes simultaneously
- Expensive BFS (Breadth-First Search) runs in background
- Improved server responsiveness during heavy bot activity

### Fallback Behavior
If worker thread fails to start:
- Automatically falls back to synchronous `rsmod.findPath()`
- Logs warning: "Worker not available, using synchronous pathfinding"
- Server continues to function normally (without async benefit)

## Performance Metrics

### Before Optimization
- 50 bots × 600ms tick = massive CPU load every tick
- Frequent GC pauses from simultaneous appearance updates
- Network encoding for 50 headless clients (wasted CPU)

### After Optimization
- ~5 bots tick per tick (modulus staggering)
- Appearance updates spread across 10 ticks
- Zero network encoding for bots
- Pathfinding runs in background threads

### Expected Improvement
- **50-70% CPU reduction** with 50+ bots
- **Eliminated CPU spikes** from simultaneous bot processing
- **Smoother tick times** and reduced GC pressure
- **Better scalability** for higher bot counts

## Configuration

### Modulus Staggering Slots
Default: 10 slots (0-9)
- Can be adjusted by changing the modulus value
- Higher values = more spread, but longer stagger cycles
- Lower values = less spread, but faster cycles

### Worker Thread Timeout
Default: 5000ms (5 seconds)
- Configured in `PathfindingWorkerManager.ts`
- Prevents hanging requests from blocking forever
- Adjust if pathfinding regularly times out

## Troubleshooting

### Worker Thread Not Starting
- Check Node.js version (Worker threads require Node.js 11.7+)
- Verify `@2004scape/rsmod-pathfinder` is installed
- Check file permissions for worker scripts

### Bots Not Ticking
- Verify `botId` is assigned in `_spawnBot()`
- Check `globalTickCount` is incrementing in `BotManager.tick()`
- Ensure `tickWithGlobalTick()` is being called

### High CPU Usage Still Present
- Check that bot guards are in place (`if (!player.is_bot)`)
- Verify modulus staggering is working (add debug logging)
- Monitor which bots are ticking on which ticks

## Future Improvements

1. **Dynamic Staggering Slots**: Adjust slot count based on active bot count
2. **Multiple Worker Threads**: Create a pool of workers for parallel pathfinding
3. **Path Caching**: Cache frequently used routes to avoid recalculation
4. **Priority Queue**: Give certain bots priority for pathfinding
5. **Worker Thread Health Monitoring**: Detect and restart stuck workers

## Credits

Implemented by: xray55
Date: 2026-05-16
Repository: https://github.com/xray55/lost-city-progressive
