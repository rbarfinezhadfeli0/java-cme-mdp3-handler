# AdminHeartbeat12Decoder.java

## File Metadata
- **Path**: `mbp-with-mbo/src/test/java/com/epam/cme/mdp3/test/gen/AdminHeartbeat12Decoder.java`
- **Type**: .java file
- **Size**: 2,822 bytes
- **Lines**: 120

## Package
`com.epam.cme.mdp3.test.gen`

## Classes
- `AdminHeartbeat12Decoder`

## Overview

This file is part of the java-cme-mdp3-handler repository. It defines the `AdminHeartbeat12Decoder` class. 

## Source Code

```java
/* Generated SBE (Simple Binary Encoding) message codec */
package com.epam.cme.mdp3.test.gen;

import org.agrona.MutableDirectBuffer;
import org.agrona.DirectBuffer;

@javax.annotation.Generated(value = {"com.epam.cme.mdp3.test.gen.AdminHeartbeat12Decoder"})
@SuppressWarnings("all")
public class AdminHeartbeat12Decoder
{
    public static final int BLOCK_LENGTH = 0;
    public static final int TEMPLATE_ID = 12;
    public static final int SCHEMA_ID = 1;
    public static final int SCHEMA_VERSION = 8;

    private final AdminHeartbeat12Decoder parentMessage = this;
    private DirectBuffer buffer;
    protected int offset;
    protected int limit;
    protected int actingBlockLength;
    protected int actingVersion;

    public int sbeBlockLength()
    {
        return BLOCK_LENGTH;
    }

    public int sbeTemplateId()
    {
        return TEMPLATE_ID;
    }

    public int sbeSchemaId()
    {
        return SCHEMA_ID;
    }

    public int sbeSchemaVersion()
    {
        return SCHEMA_VERSION;
    }

    public String sbeSemanticType()
    {
        return "0";
    }

    public DirectBuffer buffer()
    {
        return buffer;
    }

    public int offset()
    {
        return offset;
    }

    public AdminHeartbeat12Decoder wrap(
        final DirectBuffer buffer, final int offset, final int actingBlockLength, final int actingVersion)
    {
        this.buffer = buffer;
        this.offset = offset;
        this.actingBlockLength = actingBlockLength;
        this.actingVersion = actingVersion;
        limit(offset + actingBlockLength);

        return this;
    }

    public int encodedLength()
    {
        return limit - offset;
    }

    public int limit()
    {
        return limit;
    }

    public void limit(final int limit)
    {
        this.limit = limit;
    }


    public String toString()
    {
        return appendTo(new StringBuilder(100)).toString();
    }

    public StringBuilder appendTo(final StringBuilder builder)
    {
        final int originalLimit = limit();
        limit(offset + actingBlockLength);
        builder.append("[AdminHeartbeat12](sbeTemplateId=");
        builder.append(TEMPLATE_ID);
        builder.append("|sbeSchemaId=");
        builder.append(SCHEMA_ID);
        builder.append("|sbeSchemaVersion=");
        if (parentMessage.actingVersion != SCHEMA_VERSION)
        {
            builder.append(parentMessage.actingVersion);
            builder.append('/');
        }
        builder.append(SCHEMA_VERSION);
        builder.append("|sbeBlockLength=");
        if (actingBlockLength != BLOCK_LENGTH)
        {
            builder.append(actingBlockLength);
            builder.append('/');
        }
        builder.append(BLOCK_LENGTH);
        builder.append("):");

        limit(originalLimit);

        return builder;
    }
}

```

## Methods

This file contains the following methods:

- `SBE()`
- `StringBuilder()`
- `appendTo()`
- `buffer()`
- `encodedLength()`
- `limit()`
- `offset()`
- `sbeBlockLength()`
- `sbeSchemaId()`
- `sbeSchemaVersion()`
- `sbeSemanticType()`
- `sbeTemplateId()`
- `toString()`
- `wrap()`

## Fields

- `BLOCK_LENGTH`
- `SCHEMA_ID`
- `SCHEMA_VERSION`
- `TEMPLATE_ID`
- `actingBlockLength`
- `actingVersion`
- `buffer`
- `builder`
- `limit`
- `offset`
- `originalLimit`
- `parentMessage`
- `this`

