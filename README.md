# Building Controller Project

A C# smart-building controller developed with **test-driven development** for **CO2401 Software Development** (Year 2, UCLan BSc Software Engineering) — Assignment 1.

> **Result:** 100%

## About

`BuildingController` is the control class for a smart building. It manages the building's operational state and coordinates its subsystems — lights, doors, and the fire alarm — while reporting faults and emergencies to external services. The emphasis of the assignment is software quality: the controller was built strictly test-first, with a comprehensive NUnit test suite driving the design.

## Behaviour

- **State machine** over the states `open`, `closed`, `out of hours` (the initial state), plus emergency states `fire alarm` and `fire drill`, with only valid transitions permitted
- **Subsystem coordination** through injected `ILightManager`, `IDoorManager`, and `IFireAlarmManager` dependencies (e.g. opening all doors when the building opens, locking doors and switching off lights when closed)
- **Fault reporting** to an `IWebService` and email notifications through an `IEmailService` when subsystems report faults
- Input validation with meaningful `ArgumentException` messages for abnormal initial states

## Project structure

| Path | Contents |
|---|---|
| `BuildingControllerProject/` | The controller and its service/manager interfaces |
| `BuildingControllerTests/UnitTests.cs` | Full NUnit test suite (dependency-mocked, written test-first) |
| `BuildingControllerProject.sln` | Visual Studio solution |

## Running the tests

Open the solution in Visual Studio (or use `dotnet test`) and run the NUnit suite in `BuildingControllerTests`.
