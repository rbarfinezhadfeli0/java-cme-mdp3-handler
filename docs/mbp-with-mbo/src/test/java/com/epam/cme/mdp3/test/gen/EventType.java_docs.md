# EventType.java

## File Metadata
- **Path**: `mbp-with-mbo/src/test/java/com/epam/cme/mdp3/test/gen/EventType.java`
- **Type**: .java file
- **Size**: 806 bytes
- **Lines**: 39

## Package
`com.epam.cme.mdp3.test.gen`

## Enums
- `EventType`

## Overview

This file is part of the java-cme-mdp3-handler repository. 

## Source Code

```java
/* Generated SBE (Simple Binary Encoding) message codec */
package com.epam.cme.mdp3.test.gen;

@javax.annotation.Generated(value = {"com.epam.cme.mdp3.test.gen.EventType"})
public enum EventType
{
    Activation((short)5),
    LastEligibleTradeDate((short)7),
    NULL_VAL((short)255);

    private final short value;

    EventType(final short value)
    {
        this.value = value;
    }

    public short value()
    {
        return value;
    }

    public static EventType get(final short value)
    {
        switch (value)
        {
            case 5: return Activation;
            case 7: return LastEligibleTradeDate;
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

- `Activation`
- `LastEligibleTradeDate`
- `NULL_VAL`
- `value`

