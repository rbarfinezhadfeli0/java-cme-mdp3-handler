# SecurityStatistics.java

## File Metadata
- **Path**: `mbp-only/src/main/java/com/epam/cme/mdp3/mktdata/SecurityStatistics.java`
- **Type**: .java file
- **Size**: 1,086 bytes
- **Lines**: 24

## Package
`com.epam.cme.mdp3.mktdata`

## Interfaces
- `SecurityStatistics`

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

package com.epam.cme.mdp3.mktdata;

public interface SecurityStatistics {
    Price openingPrice();

    Price settlementPrice();

    Price tradingSessionHighPrice();

    Price tradingSessionLowPrice();
}

```

## Methods

This file contains the following methods:

- `Data()`
- `openingPrice()`
- `settlementPrice()`
- `tradingSessionHighPrice()`
- `tradingSessionLowPrice()`

## Fields

- `WARRANTY`

