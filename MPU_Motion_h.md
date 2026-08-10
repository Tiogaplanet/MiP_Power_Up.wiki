# File `MPU_Motion.h`

Defines the public interface for motion control in the MiP library.

## Detailed Description

This header declares the motion API used to drive, turn, and stabilize MiP.
Adam Green (Original Author) 

Samuel Trassare (Maintainer) 

Copyright (C) 2018-2026 Samuel Trassare (https://github.com/Tiogaplanet) Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0

## Members & Functions

| Type | Signature | Description |
|:---|:---|:---|
| `enum` | `uint8_t MiPDriveDirection` | Drive direction for distanceDrive(). |
| `enum` | `uint8_t MiPTurnDirection` | Turn direction for distanceDrive(). |
| `enum` | `uint8_t MiPFallDirection` | Fall direction for internal fall commands. |
| `enum` | `uint8_t MiPGetUp` | Get-up direction options. |
