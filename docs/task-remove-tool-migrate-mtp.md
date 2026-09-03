# Remove .NET Tool Support and Migrate to MTP

## Original Goal

Remove .NET Tool packaging without compatibility fallbacks, target Windows directly, and migrate the test workflow from VSTest to Microsoft Testing Platform.

## Background

NAudio 3.0.1 moved `MidiOut` to the Windows-only `NAudio.WinMM` package. The application is already Windows-only, but its previous .NET Tool packaging required a generic target framework and led to an `AssetTargetFallback` workaround. The repository uses .NET 10 and xUnit.net v3 4.0.0, which supports Microsoft Testing Platform v2 natively.

## Task Breakdown

| No. | Task | Dependencies | Verification | Status |
|---|---|---|---|---|
| 1 | Remove .NET Tool packaging and target `net10.0-windows` | None | Release build and publish | Complete |
| 2 | Enable native MTP and remove VSTest-only packages | Task 1 | `dotnet test --solution` reports MTP execution | Complete |
| 3 | Update CI and repository documentation | Tasks 1-2 | Review workflow and documentation | Complete |
| 4 | Run end-to-end validation | Tasks 1-3 | Restore, build, test, publish, and diff checks | Complete |

## Execution Order

1. Update application and test project target frameworks and packaging configuration.
2. Add the .NET 10 test runner selection and simplify test dependencies.
3. Remove NuGet publishing from CI and update developer documentation.
4. Validate the complete solution and published application.

## Current Progress

- Status: Complete
- Current step: All implementation and verification steps completed.
- Last updated: 2026-09-03

## Verification Log

| Date/Time | Verification | Result | Notes |
|---|---|---|---|
| 2026-09-03 | Configuration review | Passed | Confirmed .NET Tool packaging caused the generic-TFM constraint and xUnit.net v3 4.0.0 includes MTP v2 support. |
| 2026-09-03 | Release build | Passed | Both projects built for `net10.0-windows` with zero warnings and errors. |
| 2026-09-03 | Native MTP test run | Passed | All 45 tests passed through `dotnet test --solution`; the minimum expected test count was enforced. |
| 2026-09-03 | Windows publish and launch | Passed | Published `Edi.MIDIPlayer.exe` and executed `--help` successfully. |

## Issues and Resolutions

| Issue | Trigger | Root Cause | Resolution | Verification |
|---|---|---|---|---|
| NAudio.WinMM required a Windows TFM | NAudio 3.0.1 upgrade | Windows MIDI APIs moved to a Windows-only package | Removed .NET Tool support and targeted Windows directly | Release build and publish passed |
| `dotnet test` rejected VSTest mode on .NET 10 | xUnit.net v3 4.0.0 test run | The repository had not selected the MTP runner | Selected MTP in `global.json` and removed VSTest-only packages | All 45 tests passed with native MTP |

## Follow-ups

- None currently.

## Notes

- The application remains runnable from source with `dotnet run` and publishable as a normal Windows executable.
