# Transport System (Boats, Zeppelins, Deeprun Tram) — AscentEmu 2.4.3

This page documents how the **transport system** works in AscentEmu 2.4.3, including boats, zeppelins, and the Deeprun Tram.  
It is intended as a **reference for junior developers**, explaining architecture, data flow, critical functions, and the rationale behind recent transport desync fixes.

---

## High-Level Overview

Transports are implemented as **moving GameObjects** (`Transporter : GameObject`) that:

1. Load a movement path from DBC (`TaxiPathNode.dbc`)
2. Generate a complete timed waypoint loop
3. Update position every server tick
4. Track passengers riding the transport
5. Teleport passengers when crossing maps

Players riding transports do **not move in world-space** directly.  
Instead, their position is stored **relative to the transport**, and converted into world-space by the server.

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

These fields ensure transport state survives temporary packet inconsistencies.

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

If this data is wrong, transports will not function correctly.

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


