# OrderUpdateAction.java

## File Metadata
- **Path**: `mbp-with-mbo/src/test/java/com/epam/cme/mdp3/test/gen/OrderUpdateAction.java`
- **Type**: .java file
- **Size**: 851 bytes
- **Lines**: 41

## Package
`com.epam.cme.mdp3.test.gen`

## Enums
- `OrderUpdateAction`

## Overview

This file is part of the java-cme-mdp3-handler repository. 

## Source Code

```java
/* Generated SBE (Simple Binary Encoding) message codec */
package com.epam.cme.mdp3.test.gen;

@javax.annotation.Generated(value = {"com.epam.cme.mdp3.test.gen.OrderUpdateAction"})
public enum OrderUpdateAction
{
    New((short)0),
    Update((short)1),
    Delete((short)2),
    NULL_VAL((short)255);

    private final short value;

    OrderUpdateAction(final short value)
    {
        this.value = value;
    }

    public short value()
    {
        return value;
    }

    public static OrderUpdateAction get(final short value)
    {
        switch (value)
        {
            case 0: return New;
            case 1: return Update;
            case 2: return Delete;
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

- `Delete`
- `NULL_VAL`
- `New`
- `Update`
- `value`

