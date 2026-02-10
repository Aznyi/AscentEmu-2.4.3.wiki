# Transport System (Boats, Zeppelins, Deeprun Tram) — AscentEmu 2.4.3

This page documents how the transport system works in AscentEmu 2.4.3.  
It is intended as a reference for junior developers and contributors working on transport-related code.

---

## High-Level Overview

Transports are implemented as moving GameObjects (`Transporter : GameObject`) that:

1. Load a movement path from DBC (`TaxiPathNode.dbc`)
2. Generate a complete timed waypoint loop
3. Update position every server tick
4. Track passengers riding the transport
5. Teleport passengers when crossing maps

Players riding transports do not move in world-space directly.  
Their position is stored relative to the transport and converted to world-space by the server.

---

## Key Source Files

### Transport Core
- `src/ascent-world/TransporterHandler.h`
- `src/ascent-world/TransporterHandler.cpp`

### Movement Handling
- `src/ascent-world/MovementHandler.cpp`

### Player State
- `src/ascent-world/Player.h`
- `src/ascent-world/Player.cpp`

### Database
- `transport_data` (loaded by `ObjectMgr::LoadTransporters()`)

---

## Player Transport State

Stored on the `Player` object:

- `m_TransporterGUID`  
  Indicates the player believes they are on a transport.

- `m_CurrentTransporter`  
  Pointer to the active `Transporter`.  
  May be NULL during relog, map transfer, or cell churn.

- Local offsets (relative to the transport):
  - `m_TransporterX`
  - `m_TransporterY`
  - `m_TransporterZ`
  - `m_TransporterO`
  - `m_TransporterUnk`

- Safety fields:
  - `m_lockTransportVariables`
  - `m_transportLostTime`

---

## Transporter State

Stored on the `Transporter` object:

- `m_WayPoints`  
  Map of timestamp → position for the full loop.

- `mCurrentWaypoint`
- `mNextWaypoint`
- `m_pathTime`
- `m_timer`

- `mPassengers`  
  Map of passenger GUID → Player pointer.

---

## Transport Loading

### ObjectMgr::LoadTransporters()

**File:** `TransporterHandler.cpp`

- Loads all rows from `transport_data`
- Creates `Transporter` objects
- Calls `CreateAsTransporter()`
- Registers them via `AddTransport()`

---

### Transporter::CreateAsTransporter()

- Loads the GameObject prototype
- Sets transport period
- Generates movement waypoints
- Sets initial map and position
- Adds the transporter to the world

---

### Transporter::OnPushToWorld()

Schedules the transport update loop:

```cpp
sEventMgr.AddEvent(
    this,
    &Transporter::UpdatePosition,
    EVENT_TRANSPORTER_NEXT_WAYPOINT,
    100,
    0,
    0
);
```

This runs in the MapMgr thread.

---

## Path and Waypoint Generation

### FillPathVector(PathID, Path)

**File:** `TransporterHandler.cpp`

- Iterates `TaxiPathNode.dbc`
- Selects nodes matching the given `PathID`
- Extracts:
  - `mapid`
  - `x, y, z`
  - `actionFlag`
  - `delay` (dock wait time)

These nodes are sparse key frames, not continuous movement.

---

### Transporter::GenerateWaypoints()

Converts sparse DBC path nodes into a continuous, timed loop.

Responsibilities:

- Build key frames from DBC nodes
- Calculate distance and timing between nodes
- Apply acceleration and deceleration
- Insert interpolated waypoints every 100 ms
- Mark docking points with delays

Resulting structure:

```cpp
std::map<uint32, TWayPoint> m_WayPoints;
```

The key represents milliseconds into the loop.

---

## Transport Update Loop

### Transporter::UpdatePosition()

Executed every 100 ms.

Flow:

1. Compute current transport time:
   ```cpp
   m_timer = getMSTime() % m_period;
   ```
2. Advance current and next waypoints
3. Detect map crossings
4. Update transport position
5. Force relocation updates
6. Interpolate position and orientation

---

### Forced Relocation

```cpp
m_mapMgr->ChangeObjectLocation(this);
```

Required to:

- Trigger cell updates
- Maintain correct in-range sets
- Prevent passengers from desyncing or falling

---

## Passenger Position Calculation

Passengers store local offsets relative to the transport.

World position is calculated as:

```cpp
worldPos = transportPos + rotated(localOffset)
```

This logic exists in:

- `TransporterHandler.cpp`
- `MovementHandler.cpp`

---

## MovementHandler Transport Logic

**File:** `MovementHandler.cpp`

---

### Attach Case (Client sends `transGuid`)

- Resolve transporter
- Sync `m_CurrentTransporter`
- Update local offsets
- Remove mount auras if needed

---

### Detach Case (Client omits `transGuid`)

New behavior:

- Do not detach immediately
- Track `m_transportLostTime`
- Detach only if:
  - Missing `transGuid` exceeds ~2 seconds, or
  - Player is clearly far from the transport

Prevents false detaches during turns, docking, and Deeprun Tram segments.

---

### Guard Case (Critical Fix)

If:

- Client sends `transGuid`
- Server cannot resolve `m_CurrentTransporter`

Then:

- Do not apply raw world-space movement
- Skip position updates for that packet

Prevents desync during relog and map loading.

---

## Final Position Update Logic

### Normal Movement

```cpp
SetPosition(x, y, z, o);
```

---

### Transport-Relative Movement

```cpp
SetPosition(
    worldX,
    worldY,
    worldZ,
    orientation + transO,
    false
);
MapMgr->ChangeObjectLocation(player);
```

Raw world coordinates are never trusted while on a transport.

---

## Cross-Map Transport Transfers

### Transporter::TransportPassengers()

Correct order:

1. Remove transport from world
2. Update transport map and position
3. Re-add transport to world
4. For each passenger:
   - Compute world position
   - Send `SMSG_TRANSFER_PENDING`
   - Lock transport variables
   - Disable fall damage
   - Relocate the player

Moving the transport first ensures collision exists on arrival.

---

## Player Loading Protection

### Player::OnPushToWorld()

If `m_TransporterGUID` is set:

- Lock transport variables
- Schedule unlock after ~3 seconds

---

### Player::EventUnlockTransportVariables()

- Clears the lock
- Restores normal detach behavior

---

## Common Failure Modes

### Deeprun Tram Fall-Through

Fixed by:

- Grace timer for missing `transGuid`
- Forced relocation
- Transport-relative movement

---

### Relog / Map Change Desync

Fixed by:

- Guarding against raw world updates when `transGuid` is present

---

### Late Transport Visibility

Fixed by:

- Forcing `ChangeObjectLocation()` every update tick

---

## Call Flow Summary

### Normal Player Movement
```
Client → Movement Opcode → MovementHandler
```

### Transport Movement
```
MapMgr Event → Transporter::UpdatePosition()
```

### Transport Map Transfer
```
Transporter::TransportPassengers()
→ Player::_Relocate()
→ Player::OnPushToWorld()
```

---

## Debugging Tips

Useful values to log:

- `movement_info.transGuid`
- `m_CurrentTransporter`
- `m_transportLostTime`
- `m_lockTransportVariables`

Common failure pattern:

1. Client sends `transGuid`
2. Server transporter pointer is NULL
3. Raw world-space movement applied
4. Player desyncs or falls

---

## Glossary

- **transGuid** — Transport GUID from client movement packets
- **Offsets** — Player position relative to the transport
- **Cell churn** — Object crossing grid boundaries
- **Worldport** — Server-driven map transfer

---

## Key Functions to Know

- `ObjectMgr::LoadTransporters()`
- `Transporter::GenerateWaypoints()`
- `Transporter::UpdatePosition()`
- `Transporter::TransportPassengers()`
- MovementHandler transport logic
- `Player::OnPushToWorld()`
