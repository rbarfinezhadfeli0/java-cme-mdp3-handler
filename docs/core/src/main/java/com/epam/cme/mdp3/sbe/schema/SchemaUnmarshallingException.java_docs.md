# SchemaUnmarshallingException.java

## File Metadata
- **Path**: `core/src/main/java/com/epam/cme/mdp3/sbe/schema/SchemaUnmarshallingException.java`
- **Type**: .java file
- **Size**: 1,618 bytes
- **Lines**: 38

## Package
`com.epam.cme.mdp3.sbe.schema`

## Classes
- `SchemaUnmarshallingException`

## Overview

This file is part of the java-cme-mdp3-handler repository. It defines the `SchemaUnmarshallingException` class. 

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

package com.epam.cme.mdp3.sbe.schema;

public class SchemaUnmarshallingException extends Exception {
    private static final long serialVersionUID = 1944148130312471541L;

    public SchemaUnmarshallingException() {
        super();
    }

    public SchemaUnmarshallingException(String message) {
        super(message);
    }

    public SchemaUnmarshallingException(String message, Throwable cause) {
        super(message, cause);
    }

    public SchemaUnmarshallingException(Throwable cause) {
        super(cause);
    }

    public SchemaUnmarshallingException(String message, Throwable cause, boolean enableSuppression, boolean writableStackTrace) {
        super(message, cause, enableSuppression, writableStackTrace);
    }
}

```

## Methods

This file contains the following methods:

- `Data()`
- `SchemaUnmarshallingException()`

## Fields

- `WARRANTY`
- `serialVersionUID`

