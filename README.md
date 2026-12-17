# Dasceq VR Interaction Assessment

## Project Overview

This project is a Virtual Reality interaction prototype developed as part of the Dasceq Unity Developer Intern assessment. It demonstrates controller-based interaction, tracked-hand grabbing, physics-based object manipulation, and an in-world VR dashboard.

## Development Environment

| Component             | Details                 |
|---                    |                      ---|
| Game Engine           | Unity 6.4 (6000.4.6f1)  |
| Target Headset        | Meta Quest 3S           |
| SDK                   | Meta XR All-in-One SDK  |
| Interaction Framework | Meta XR Interaction SDK |
| Platform              | Android                 |
| Programming Language  | C#                      |

## Implemented Features

### VR Object Interaction
- Controller-based grabbing and releasing.
- Hand-tracking-based grabbing.
- Recorded hand grab snap poses for cube, sphere, and cylinder.
- Rigidbody-based physics and collision behaviour.
- Object throwing and dropping.

### VR Dashboard
- World-space dashboard interface.
- Elapsed-time display.
- Reset timer functionality.
- Restart task functionality.

### Environment
- Basic VR training environment.
- Interactive objects and table setup.
- VR-accessible dashboard buttons.

## Controls

- Left controller joystick: Movement.
- Right controller joystick: Rotation.
- Controllers: Grab and release objects.
- Tracked hands: Grab objects using hand tracking.
- Dashboard: Use the VR interaction ray to select buttons.

## Project Setup

1. Install Unity 6.4.
2. Open the project through Unity Hub.
3. Allow Unity to resolve and import the required packages.
4. Connect a Meta Quest 3S headset.
5. Use Meta Horizon Link to test the project in Play Mode.

## Android Build

1. Open the project in Unity.
2. Navigate to File → Build Profiles.
3. Select Android.
4. Ensure the training scene is included.
5. Verify Android architecture and XR settings.
6. Build the project as an APK.
7. Install the APK on a compatible Meta Quest headset.

## Current Implementation Scope

This submission focuses on the VR interaction prototype and the features listed above.

The following assessment features are not completed in this version:
- Socket-based object validation and placement.
- Automatic task completion and door-opening sequence.
- Remaining-object counter.
- Wrist-mounted hand menu.

## Target Platform

Meta Quest 3S

## Developer

GRAPHICKYY