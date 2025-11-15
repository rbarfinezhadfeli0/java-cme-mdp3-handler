# MDEntryTypeDailyStatistics.java

## File Metadata
- **Path**: `mbp-with-mbo/src/test/java/com/epam/cme/mdp3/test/gen/MDEntryTypeDailyStatistics.java`
- **Type**: .java file
- **Size**: 998 bytes
- **Lines**: 43

## Package
`com.epam.cme.mdp3.test.gen`

## Enums
- `MDEntryTypeDailyStatistics`

## Overview

This file is part of the java-cme-mdp3-handler repository. 

## Source Code

```java
/* Generated SBE (Simple Binary Encoding) message codec */
package com.epam.cme.mdp3.test.gen;

@javax.annotation.Generated(value = {"com.epam.cme.mdp3.test.gen.MDEntryTypeDailyStatistics"})
public enum MDEntryTypeDailyStatistics
{
    SettlementPrice((byte)54),
    ClearedVolume((byte)66),
    OpenInterest((byte)67),
    FixingPrice((byte)87),
    NULL_VAL((byte)0);

    private final byte value;

    MDEntryTypeDailyStatistics(final byte value)
    {
        this.value = value;
    }

    public byte value()
    {
        return value;
    }

    public static MDEntryTypeDailyStatistics get(final byte value)
    {
        switch (value)
        {
            case 54: return SettlementPrice;
            case 66: return ClearedVolume;
            case 67: return OpenInterest;
            case 87: return FixingPrice;
        }

        if ((byte)0 == value)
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

- `ClearedVolume`
- `FixingPrice`
- `NULL_VAL`
- `OpenInterest`
- `SettlementPrice`
- `value`

