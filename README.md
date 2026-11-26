# Nori Automotive

Nori Automotive is an independent Android dashboard and local vehicle-data analysis bridge for Foxwell i50 diagnostic tablets. It preserves the existing Foxwell diagnostic engine and database updater while adding a Nori-style interface.

## Project scope

- Native Android home dashboard, app picker and system health display.
- Local vehicle-data bridge, recorded-data decoding and AI-assisted diagnostic analysis.
- Device-specific root capability checks, with no new firmware flashing or bootloader unlocking.
- Performance improvements, explicit voice controls and a reversible update builder.

## Status

The working launcher has been confirmed by its owner. The 1.7 responsive dashboard and separate bridge update have passed host-side tests; the 1.7 Android installation, physical performance, voice playback and live Foxwell feed still require device validation. The source package is an initial integration snapshot, not a complete Android firmware or independently installable distribution.

The full source snapshot, build instructions and tests are pending bulk upload. This README establishes the repository without publishing any device-specific information.

## Privacy and safety

Do not commit signing keys, vendor passwords, proprietary APKs, device images, licenses, vehicle recordings, VINs, serial numbers, credentials or private network configuration. Keep the original scanner's diagnostics and update tools intact. The experimental bridge is intended for local testing, not public internet exposure.
