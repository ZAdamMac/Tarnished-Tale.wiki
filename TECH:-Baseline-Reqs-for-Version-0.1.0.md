# Introduction
With TT now officially the "development priority" at Patch Savage Labs, and the full scope of the project is becoming clear, it's become useful to come up with an action plan to implement actual versioning beyond the git VCS.

To that end, we're laying out the following requirements.

# Requirements for the Release Candidate for Version 0.1.0 "Playtest Beta"

## Player Features:
- Ability to Generate Characters
- Simplified User Management (uname/pwd AUTH)
- Character Generation
- Combat
- Inventory Management
- Simplified Movement

## Server Features:
- Rules Adjudication for the Above
- Pass Unit Tests (To Be Designed)
- Parse from config files for:
    - Rooms
    - Races
    - Skills
    - Items
    - NPCs
- GlobalRefresh and LocalRefresh Encoded
- Botting for Static NPCs
- Admin Panel Improvements to include online DB modification.