Modern Spell System Architecture Documentation

=====================================================================
MAIN ARCHITECTURE OVERVIEW
=====================================================================

The spell system has been redesigned from a mutation-heavy legacy model
into a layered, DBC-driven, database-override architecture.

Design Goals: - Minimize hardcoded mutation - Improve auditability -
Enable SQL-based live tuning - Preserve 2.4.3 DBC fidelity - Support hot
reload - Gradually retire SpellFixes.cpp

Layered Model:

1)  Base DBC Load
2)  Database Overrides (spell_dbc_overrides)
3)  Runtime Resolution Layer (SpellInfo-style)
4)  Minimal Legacy Fix Layer (SpellFixes.cpp)

===================================================================== 1.
BASE DBC LOAD
=====================================================================

At world startup, the following DBCs are loaded:

-   Spell.dbc
-   SpellDuration.dbc
-   SpellRange.dbc
-   SpellCastTimes.dbc
-   SpellRadius.dbc
-   SpellClassOptions.dbc
-   SpellShapeshiftForm.dbc
-   SpellItemEnchantment.dbc
-   and dependent DBCs

This layer represents pure client 2.4.3 data. No mutation occurs here.

===================================================================== 2.
DATABASE-DRIVEN OVERRIDES
=====================================================================

Table: spell_dbc_overrides

Purpose: - Correct inaccurate DBC values - Apply server policy tuning -
Modify proc flags - Adjust attributes - Change cooldowns - Fix targeting
flags

Load Order: Load DBCs → Snapshot baseline → Apply overrides → Build
runtime resolution

Hot Reload:

.reloadtable spell_dbc_overrides

Reload flow: 1) Restore baseline 2) Reapply overrides 3) Rebuild
resolution layer

This prevents cumulative mutation stacking.

===================================================================== 3.
RUNTIME RESOLUTION LAYER
=====================================================================

The resolution layer computes derived spell values:

-   Effective duration
-   Effective cast time
-   Effective range
-   Proc mask resolution
-   Attribute masking
-   Targeting resolution

Centralizing derived value calculation eliminates scattered logic and
reduces desync risk.

===================================================================== 4.
LEGACY LAYER – SpellFixes.cpp
=====================================================================

SpellFixes.cpp remains but is intentionally reduced in scope.

Allowed responsibilities: - Engine-level corrections not representable
in DBC - Combat system edge cases - Special scripting logic - Proc
anomalies not safely expressible via SQL

NOT allowed going forward: - Mass DBC overrides - Cooldown rewrites -
Rank chain rewrites - Duration/range mass edits

These belong in spell_dbc_overrides.

=====================================================================
COOLDOWN HANDLING
=====================================================================

Old Model: Cooldown mutation inside SpellFixes.cpp (hard to audit,
required recompile)

New Model: Prefer DBC correctness Apply changes via SQL overrides
Resolve via runtime layer Avoid cumulative mutation

Optional Debug Flags:

CooldownDebug = 1 PostProcessDebug = 1

=====================================================================
SCHEMA DOCUMENTATION
=====================================================================

Table: spell_dbc_overrides

Key Fields: - spell_id (primary reference) - override_mask (which fields
are overridden) - attribute overrides - cooldown override - range
override - duration override - proc flag override

Overrides apply after baseline restoration.

=====================================================================
MIGRATION GUIDE (FROM STOCK ASCENT)
=====================================================================

Step 1: Audit SpellFixes.cpp

Step 2: Identify direct DBC field mutations

Step 3: Convert simple mutations into SQL overrides

Step 4: Remove redundant C++ mutation

Step 5: Retest via hot reload

Goal: SpellFixes.cpp becomes minimal and surgical.

=====================================================================
DEVELOPER DEBUGGING GUIDE
=====================================================================

When debugging a spell:

1)  Verify DBC baseline values
2)  Check spell_dbc_overrides table
3)  Reload overrides
4)  Validate runtime resolution values
5)  Confirm no residual mutation in SpellFixes.cpp

Use debug flags to trace resolution.

=====================================================================
COMPARISON: ORIGINAL VS MODERN SYSTEM
=====================================================================

Original Ascent: - Heavy hardcoded mutation - No hot reload - Poor
auditability - Scattered derived logic

Modern System: - Layered architecture - SQL-driven tuning - Hot reload
support - Centralized runtime resolution - Safer mutation model

=====================================================================
CHANGELOG SUMMARY (STRUCTURAL)
=====================================================================

-   Introduced layered spell architecture
-   Added spell_dbc_overrides table
-   Implemented baseline snapshot system
-   Enabled hot reload
-   Reduced SpellFixes.cpp mutation scope
-   Centralized runtime resolution

=====================================================================
FUTURE ROADMAP
=====================================================================

-   Complete SpellInfo refactor
-   Automated detection of redundant SpellFixes entries
-   CMangos DBC structural validation tooling
-   SQL migration generator for legacy fixes
-   Config-driven policy layer

=====================================================================
END OF DOCUMENT
=====================================================================
