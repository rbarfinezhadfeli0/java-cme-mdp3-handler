# TradeHandler.java

## File Metadata
- **Path**: `mbp-only/src/main/java/com/epam/cme/mdp3/mktdata/TradeHandler.java`
- **Type**: .java file
- **Size**: 1,637 bytes
- **Lines**: 39

## Package
`com.epam.cme.mdp3.mktdata`

## Classes
- `TradeHandler`

## Overview

This file is part of the java-cme-mdp3-handler repository. It defines the `TradeHandler` class. 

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

import com.epam.cme.mdp3.FieldSet;
import com.epam.cme.mdp3.core.channel.ChannelContext;

// implementation should be complete
public class TradeHandler extends AbstractMktDataHandler {
    public TradeHandler(final ChannelContext channelContext, final int securityId, final int subscriptionFlags) {
        super(channelContext, securityId, subscriptionFlags);
    }

    public void updateTradeSummary(final FieldSet tradeEntry) {
        throw new UnsupportedOperationException();
    }


    public void updateElectronicVolume(final FieldSet incrementEntry) {
        throw new UnsupportedOperationException();
    }


    @Override
    public void clear() {
        throw new UnsupportedOperationException();
    }
}

```

## Methods

This file contains the following methods:

- `Data()`
- `TradeHandler()`
- `UnsupportedOperationException()`
- `clear()`
- `updateElectronicVolume()`
- `updateTradeSummary()`

## Fields

- `WARRANTY`

