# AirBuddy Online Database (Home-First Architecture)

AirBuddy Online is designed around a **home-first data model**.

Instead of devices existing in isolation, every AirBuddy device belongs to a home, and homes belong to real people (via Buwana identity). This allows privacy, shared access, community modes, and public transparency — all built on the same structure.

---

# 🏠 Core Philosophy

AirBuddy Online follows these principles:

- Homes are the primary unit.
- People (via Buwana IDs) own homes.
- Devices live inside homes.
- Rooms organize devices inside homes.
- Telemetry is tied to devices.
- Privacy is configurable at the home level.
- Security is enforced at the device key level.
- Time-series data is optimized for querying and scale.

---

# Database Structure Overview

## 1️⃣ homes_tb

Represents a real-world home, household, lab, office, or installation.

Each home:

- Has one owner (Buwana user)
- Has a privacy setting
- Can contain multiple rooms
- Can contain multiple devices
- Can have multiple members

### Key Fields

- `home_id` – Primary identifier
- `owner_buwana_id` – References users_tb.buwana_id
- `home_name` – User-defined name
- `time_zone` – Used for dashboard rendering
- `privacy_level` – Controls visibility
  - `private`
  - `shared_link`
  - `community`
  - `public`
- `created_at`

### Privacy Model

| Level        | Meaning |
|--------------|----------|
| private      | Only members can see |
| shared_link  | Accessible via secure link |
| community    | Visible to community members |
| public       | Fully public data |

---

## 2️⃣ home_memberships_tb

Controls who has access to a home.

This table enables collaborative AirBuddy use.

### Roles

- `owner`
- `admin`
- `member`
- `viewer`

A user can belong to multiple homes.

On deletion of a home, memberships cascade automatically.

---

## 3️⃣ rooms_tb

Organizes devices within a home.

Examples:
- Living Room
- Bedroom
- Office
- Outdoor Patio

### Features

- Each room belongs to one home
- Room names are unique per home
- Optional `floor`
- Optional `notes`

If a home is deleted, its rooms are automatically deleted.

---

## 4️⃣ devices_tb

Represents physical AirBuddy hardware units.

Each device:

- Has a globally unique `device_uid` (e.g., AB-2049)
- Can belong to a home
- Can belong to a room
- Can be claimed by a user
- Tracks firmware version
- Tracks last seen time

### Status Values

- `active`
- `disabled`
- `retired`

### Important Design Choices

- If a home is deleted → device home_id becomes NULL
- If a room is deleted → device room_id becomes NULL
- If a user is deleted → claimed_by becomes NULL

This prevents accidental data loss.

---

## 5️⃣ device_keys_tb

Security layer for device authentication.

**Critical Rule:**
Raw device keys are never stored.
Only SHA-256 hashes are stored.

### Purpose

- Authenticate devices sending telemetry
- Allow key rotation
- Allow revocation

### Fields

- `key_hash` – SHA-256 hex
- `label` – Human readable label (e.g., “Factory Key”)
- `revoked_at` – Enables revocation without deletion

If a device is deleted, its keys are automatically deleted.

---

## 6️⃣ telemetry_readings_tb

Stores all AirBuddy sensor data (time-series).

This is the core measurement table.

Each record contains:

- `device_id`
- `recorded_at` (when device measured)
- `received_at` (when server received)
- Optional GPS:
  - `lat`
  - `lon`
  - `alt_m`
- `values_json` – Sensor values
- `confidence_json` – Confidence ratings
- `flags_json` – Status flags

### Why JSON?

AirBuddy is sensor-flexible.

Different firmware versions may send:

- CO2
- Temperature
- Humidity
- VOC
- AQI
- Pressure
- Future sensor expansions

JSON allows schema evolution without migrations.

---

# Data Flow

1. Device authenticates using hashed key.
2. Telemetry is submitted.
3. Server validates:
   - Device exists
   - Key valid and not revoked
4. Telemetry is stored.
5. `last_seen_at` updated.
6. Home dashboards query by:
   - home_id
   - device_id
   - recorded_at range

---

# Relationships Overview

users_tb (Buwana identity)
↓
homes_tb
↓
rooms_tb
↓
devices_tb
↓
telemetry_readings_tb


Access control:



users_tb
↓
home_memberships_tb
↓
homes_tb


Security layer:



devices_tb
↓
device_keys_tb


---

# Performance Considerations

Indexes are optimized for:

- Querying device telemetry by time range
- Querying recent device activity
- Filtering by home
- Filtering by last seen
- Revoked key lookups

Time-series querying uses:

- `(device_id, recorded_at)` composite index
- `recorded_at` index
- `received_at` index

---

# Home-First Benefits

This architecture enables:

- Multi-device homes
- Multi-user collaboration
- Per-home privacy control
- Clean data ownership boundaries
- Device portability between homes
- Community and public dashboards
- Future expansion into:
  - Community hubs
  - Regional air networks
  - Global transparency maps

---

# Summary

AirBuddy Online is:

- Identity-anchored (Buwana)
- Home-centered
- Device-secure
- Time-series optimized
- Privacy configurable
- Sensor flexible
- Built for scale

It supports:

- A single AirBuddy in one room
- A family home with many devices
- A community network
- A global public air data layer

All using the same schema.

