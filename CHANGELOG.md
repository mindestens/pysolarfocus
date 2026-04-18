# Changelog

All notable changes to this project will be documented in this file.

## v5.1.6 - Python Compatibility Release

### Changed
- Relaxed package Python requirement from `~=3.13.0` to `>=3.13` in `pyproject.toml`
- Relaxed `packaging` dependency from `~=24.0` to `>=24.0` in `pyproject.toml`
- Aligned `uv.lock` Python requirement to `>=3.13`
- Bumped package version to `5.1.6`

### Why
- Home Assistant base image updates can upgrade Python minor versions (e.g. 3.13 → 3.14); v5.1.5 metadata was too restrictive and blocked installation on newer versions.
- Home Assistant may ship with newer `packaging` versions (e.g. 26.x); the tight `~=24.0` constraint caused dependency conflicts during `pip install`.

### Impact
- Restores install compatibility for newer Home Assistant Python environments.
- Eliminates dependency conflict with newer `packaging` versions already present in Home Assistant.
- No functional runtime changes to component logic.

## Summary

This release adds support for Solarfocus API version **v25.050** (now default) and fixes a critical bug in heating circuit register offsets that affected temperature readings in older API versions.

## Critical Bug Fix

### Issue
The pysolarfocus library had incorrect register offsets for heating circuit sensors, causing multiple issues:
- **Wrong temperature values** being read from Modbus registers in API versions < v25.030
- **ValueError exceptions**: `Sensor sensor.solarfocus_heating_circuit_1_state provides state value 'xx', which is not in the list of options provided`
- **Invalid enum values** due to reading wrong registers (e.g., state sensor showing value 50 instead of valid 0-31 range)

**Affected registers:**
- Target supply temperature: Was using offset 4, should be offset 5
- Target room temperature: Was using offset 5, should be offset 6  
- Indoor temperature external: Was using offset 6, should be offset 7

**Impact:** Users with API versions < v25.030 were reading incorrect temperature values from wrong Modbus registers, causing sensor errors and unreliable data.

### Fix
Updated register offsets in pysolarfocus library (v5.1.5) to match Solarfocus Modbus documentation:
```python
# Before (incorrect)
TargetSupplyTemperature: InputRegister(4, RegisterDataType.FLOAT_SIGNED, 1, 10)
# After (correct) 
TargetSupplyTemperature: InputRegister(5, RegisterDataType.FLOAT_SIGNED, 1, 10)
```

## Changes

### Added
- **Support for Solarfocus API version v25.050** (now default for new installations)
- Added `config_entry` property to `SolarfocusDataUpdateCoordinator` for proper entity access

### Changed  
- **Default API version: v25.050** (previous: v23.020)
- Updated dependency to `pysolarfocus==5.1.5` (includes register offset fix + v25.050 support)
- Compressor speed unit: "rpm" → "U/min" (matches German-speaking target audience)

### Fixed
- **Critical:** Fixed heating circuit register offsets in pysolarfocus for API versions < v25.030
- Resolved entity unique_id generation error by adding coordinator.config_entry property

## Technical Details

### Why v25.050?

Solarfocus has released newer firmware versions (v25.xxx series) with improved Modbus implementations. Setting v25.050 as default ensures:
- New users get the most recent and stable API version
- Better compatibility with current Solarfocus firmware
- Reduced need for manual configuration during setup

### Coordinator Fix

Added public `config_entry` property to coordinator to fix entity creation:
```python
# In coordinator.py __init__:
self.config_entry = entry  # Add public property for entity access
```

This resolves the AttributeError when entities tried to access `coordinator.config_entry.entry_id` for unique_id generation.

## Testing

Tested with:
- Home Assistant 2025.1.x
- Solarfocus Vampair heat pump  
- API version v25.050
- Configuration: 2 heating circuits, 1 buffer, 1 boiler, 1 heat pump
- Docker test environment

All entities created successfully with:
- ✅ Correct temperature readings from proper Modbus registers
- ✅ v25.050 API working correctly
- ✅ No breaking changes to existing installations
- ✅ Proper unique_id generation

## Documentation

- Updated README.md with v25.050 information
- Updated manifest.json dependency to pysolarfocus==5.1.5
- Created PATCH_INSTRUCTIONS.md documenting the register offset fix

## Dependency Changes

**Required:** `pysolarfocus==5.1.5`
- Includes register offset fix for heating circuits
- Adds support for API version v25.050
- Maintains backward compatibility with older API versions
- Note: This patch should be submitted upstream to https://github.com/LavermanJJ/pysolarfocus

## Migration Guide

**No migration required!** This release is fully backward compatible.

For users who want German friendly names on existing installations:
1. Update the integration via HACS
2. Restart Home Assistant
3. Friendly names automatically update to German (Entity IDs unchanged)

## Screenshots

[Would include screenshots showing German friendly names with English Entity IDs]

## Checklist

- [x] No breaking changes
- [x] All existing Entity IDs preserved
- [x] German localization complete for all platforms
- [x] API v25.050 support added
- [x] Default API version updated to v25.050
- [x] Documentation updated (README, CHANGELOG)
- [x] Tested with real hardware
- [x] pysolarfocus dependency updated

## Related Issues

Closes #[issue_number] (if applicable)

---

# TECHNICAL DETAILS

## 1. Heating Circuit Register Offset Fix

**Root Cause:** Code assumed register layout changed at V_25_030. Specification proves registers 1104 doesn't exist - sequence jumps from 1103 to 1105. Register layout is consistent across all API versions.

**Changed:** Removed API version check and corrected offsets from 4,5,6 to 5,6,7 (registers 1105-1107) for circulator_pump, mixer_valve, and state.

**Impact:** All users with API < V_25_030 (majority of installations) were reading wrong registers causing incorrect pump status, mixer position, and heating circuit state.

---

## 2. Buffer Register Offset Fix

**Root Cause:** Same flawed pattern as heating circuit - incorrectly assumed layout changes at V_25_030.

**Changed:** Removed API version check and corrected offsets from 2,3,4 to 3,4,5 (registers 1903-1905) for pump, state, and mode. Also made x35_temperature (register 1902) available for all buffer types.

**Impact:** Users with API < V_25_030 experienced incorrect buffer charging status and operating mode readings, affecting system efficiency monitoring.

---

## 3. Heat Pump Defrost Register Offset Fix

**Root Cause:** Register 2305 doesn't exist in specification. Sequence: 2304 (EVU Lock) → 2306 (Defrost) → 2307 (Boiler charge).

**Changed:** Moved defrost_active and boiler_charge outside API version check. Corrected offsets from 5,6 to 6,7 (registers 2306-2307). Energy registers remain version-dependent (correct per spec).

**Impact:** All heat pump installations with API < V_25_030 couldn't monitor defrost cycles and boiler charge correctly, affecting troubleshooting and winter operation.

---

## 4. V_25_050 API Version Support

**Changed:** Added `V_25_050 = "25.050"` to ApiVersions enum in `__init__.py`.

**Impact:** Enables integration of latest Solarfocus systems. Without this, v25.050 systems get "Invalid API version" errors during setup.

---

## Documentation Reference

**Source:** Solarfocus ecomanager-touch Modbus TCP Registerdaten (DR-0180-DE / v13-251216)  
**Key Finding:** Registers 1104 and 2305 don't exist. Basic status registers use consistent offsets across all API versions - only energy registers have legitimate version-dependent offsets.

---

## Files Changed

- `src/pysolarfocus/__init__.py` - Added V_25_050 enum value
- `src/pysolarfocus/components/heating_circuit.py` - Fixed offsets 5,6,7 for all versions
- `src/pysolarfocus/components/buffer.py` - Fixed offsets 3,4,5 for all versions, added x35_temperature
- `src/pysolarfocus/components/heat_pump.py` - Fixed defrost/boiler_charge offsets 6,7 for all versions

---

## Version History
- **v5.1.5:** Register offset fixes + V_25_050 support (this release)
- **v5.1.4:** Previous stable version
