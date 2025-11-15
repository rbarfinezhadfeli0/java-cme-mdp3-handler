# MDUpdateAction.java

## File Metadata
- **Path**: `mbp-with-mbo/src/test/java/com/epam/cme/mdp3/test/gen/MDUpdateAction.java`
- **Type**: .java file
- **Size**: 1,028 bytes
- **Lines**: 47

## Package
`com.epam.cme.mdp3.test.gen`

## Enums
- `MDUpdateAction`

## Overview

This file is part of the java-cme-mdp3-handler repository. 

## Source Code

```java
/* Generated SBE (Simple Binary Encoding) message codec */
package com.epam.cme.mdp3.test.gen;

@javax.annotation.Generated(value = {"com.epam.cme.mdp3.test.gen.MDUpdateAction"})
public enum MDUpdateAction
{
    New((short)0),
    Change((short)1),
    Delete((short)2),
    DeleteThru((short)3),
    DeleteFrom((short)4),
    Overlay((short)5),
    NULL_VAL((short)255);

    private final short value;

    MDUpdateAction(final short value)
    {
        this.value = value;
    }

    public short value()
    {
        return value;
    }

    public static MDUpdateAction get(final short value)
    {
        switch (value)
        {
            case 0: return New;
            case 1: return Change;
            case 2: return Delete;
            case 3: return DeleteThru;
            case 4: return DeleteFrom;
            case 5: return Overlay;
        }

        if ((short)255 == value)
        {
            return NULL_VAL;
        }

        throw new IllegalArgumentException("Unknown value: " + value);
    }
}

```

## Methods

This file contains the following methods:

- `IllegalArgumentException()`
- `SBE()`
- `get()`
- `value()`

## Fields

- `Change`
- `Delete`
- `DeleteFrom`
- `DeleteThru`
- `NULL_VAL`
- `New`
- `Overlay`
- `value`

