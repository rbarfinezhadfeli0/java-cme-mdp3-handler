# AggressorSide.java

## File Metadata
- **Path**: `mbp-with-mbo/src/test/java/com/epam/cme/mdp3/test/gen/AggressorSide.java`
- **Type**: .java file
- **Size**: 841 bytes
- **Lines**: 41

## Package
`com.epam.cme.mdp3.test.gen`

## Enums
- `AggressorSide`

## Overview

This file is part of the java-cme-mdp3-handler repository. 

## Source Code

```java
/* Generated SBE (Simple Binary Encoding) message codec */
package com.epam.cme.mdp3.test.gen;

@javax.annotation.Generated(value = {"com.epam.cme.mdp3.test.gen.AggressorSide"})
public enum AggressorSide
{
    NoAggressor((short)0),
    Buy((short)1),
    Sell((short)2),
    NULL_VAL((short)255);

    private final short value;

    AggressorSide(final short value)
    {
        this.value = value;
    }

    public short value()
    {
        return value;
    }

    public static AggressorSide get(final short value)
    {
        switch (value)
        {
            case 0: return NoAggressor;
            case 1: return Buy;
            case 2: return Sell;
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

- `Buy`
- `NULL_VAL`
- `NoAggressor`
- `Sell`
- `value`

