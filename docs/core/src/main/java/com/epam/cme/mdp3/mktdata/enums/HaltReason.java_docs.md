# HaltReason.java

## File Metadata
- **Path**: `core/src/main/java/com/epam/cme/mdp3/mktdata/enums/HaltReason.java`
- **Type**: .java file
- **Size**: 1,894 bytes
- **Lines**: 51

## Package
`com.epam.cme.mdp3.mktdata.enums`

## Enums
- `HaltReason`

## Overview

This file is part of the java-cme-mdp3-handler repository. 

## Source Code

```java
/*
 * Copyright 2004-2016 EPAM Systems
 * This file is part of Java Market Data Handler for CME Market Data (MDP 3.0).
 * Java Market Data Handler for CME Market Data (MDP 3.0) is free software: you can redistribute it and/or modify it under the terms of the
 * GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.
 * Java Market Data Handler for CME Market Data (MDP 3.0) is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY;
 * without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
 * See the GNU General Public License for more details.
 * You should have received a copy of the GNU General Public License along with Java Market Data Handler for CME Market Data (MDP 3.0).
 * If not, see <http://www.gnu.org/licenses/>.
 */

package com.epam.cme.mdp3.mktdata.enums;

public enum HaltReason {
    GroupSchedule((short) 0),
    SurveillanceIntervention((short) 1),
    MarketEvent((short) 2),
    InstrumentActivation((short) 3),
    InstrumentExpiration((short) 4),
    Unknown((short) 5),
    RecoveryInProcess((short) 6);

    final short value;

    HaltReason(short value) {
        this.value = value;
    }

    public static HaltReason fromFIX(final short val) {
        switch (val) {
            case 0:
                return GroupSchedule;
            case 1:
                return SurveillanceIntervention;
            case 2:
                return MarketEvent;
            case 3:
                return InstrumentActivation;
            case 4:
                return InstrumentExpiration;
            case 5:
                return Unknown;
            case 6:
                return RecoveryInProcess;
            default:
                throw new IllegalStateException("Not implemented value: " + val);
        }
    }
}

```

## Methods

This file contains the following methods:

- `Data()`
- `IllegalStateException()`
- `fromFIX()`

## Fields

- `GroupSchedule`
- `InstrumentActivation`
- `InstrumentExpiration`
- `MarketEvent`
- `RecoveryInProcess`
- `SurveillanceIntervention`
- `Unknown`
- `WARRANTY`
- `value`

