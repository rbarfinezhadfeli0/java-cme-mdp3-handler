# DefaultScheduledServiceHolder.java

## File Metadata
- **Path**: `core/src/main/java/com/epam/cme/mdp3/service/DefaultScheduledServiceHolder.java`
- **Type**: .java file
- **Size**: 1,714 bytes
- **Lines**: 40

## Package
`com.epam.cme.mdp3.service`

## Classes
- `DefaultScheduledServiceHolder`

## Overview

This file is part of the java-cme-mdp3-handler repository. It defines the `DefaultScheduledServiceHolder` class. 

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

package com.epam.cme.mdp3.service;

import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;


/**
 * Default SCHEDULER to use in MDP Handler for scheduled tasks in case if user application does not provide with own service.
 */
public class DefaultScheduledServiceHolder {
    private static final ScheduledExecutorService SCHEDULER = Executors.newScheduledThreadPool(1);

    static {
        Runtime.getRuntime().addShutdownHook(new Thread(DefaultScheduledServiceHolder::shutdown));
    }

    private DefaultScheduledServiceHolder() {
    }

    public static ScheduledExecutorService getScheduler() {
        return SCHEDULER;
    }

    public synchronized static void shutdown() {
        if (!getScheduler().isShutdown() && !getScheduler().isTerminated()) getScheduler().shutdown();
    }
}

```

## Methods

This file contains the following methods:

- `Data()`
- `DefaultScheduledServiceHolder()`
- `Thread()`
- `getScheduler()`
- `shutdown()`

## Fields

- `SCHEDULER`
- `WARRANTY`

