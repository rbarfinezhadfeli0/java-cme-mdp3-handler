# DecimalQtyEncoder.java

## File Metadata
- **Path**: `mbp-with-mbo/src/test/java/com/epam/cme/mdp3/test/gen/DecimalQtyEncoder.java`
- **Type**: .java file
- **Size**: 2,137 bytes
- **Lines**: 112

## Package
`com.epam.cme.mdp3.test.gen`

## Classes
- `DecimalQtyEncoder`

## Overview

This file is part of the java-cme-mdp3-handler repository. It defines the `DecimalQtyEncoder` class. 

## Source Code

```java
/* Generated SBE (Simple Binary Encoding) message codec */
package com.epam.cme.mdp3.test.gen;

import org.agrona.MutableDirectBuffer;

@javax.annotation.Generated(value = {"com.epam.cme.mdp3.test.gen.DecimalQtyEncoder"})
@SuppressWarnings("all")
public class DecimalQtyEncoder
{
    public static final int ENCODED_LENGTH = 4;
    private int offset;
    private MutableDirectBuffer buffer;

    public DecimalQtyEncoder wrap(final MutableDirectBuffer buffer, final int offset)
    {
        this.buffer = buffer;
        this.offset = offset;

        return this;
    }

    public MutableDirectBuffer buffer()
    {
        return buffer;
    }

    public int offset()
    {
        return offset;
    }

    public int encodedLength()
    {
        return ENCODED_LENGTH;
    }

    public static int mantissaEncodingOffset()
    {
        return 0;
    }

    public static int mantissaEncodingLength()
    {
        return 4;
    }

    public static int mantissaNullValue()
    {
        return 2147483647;
    }

    public static int mantissaMinValue()
    {
        return -2147483647;
    }

    public static int mantissaMaxValue()
    {
        return 2147483647;
    }

    public DecimalQtyEncoder mantissa(final int value)
    {
        buffer.putInt(offset + 0, value, java.nio.ByteOrder.LITTLE_ENDIAN);
        return this;
    }


    public static int exponentEncodingOffset()
    {
        return 4;
    }

    public static int exponentEncodingLength()
    {
        return 0;
    }

    public static byte exponentNullValue()
    {
        return (byte)-128;
    }

    public static byte exponentMinValue()
    {
        return (byte)-127;
    }

    public static byte exponentMaxValue()
    {
        return (byte)127;
    }

    public byte exponent()
    {
        return (byte)-4;
    }

    public String toString()
    {
        return appendTo(new StringBuilder(100)).toString();
    }

    public StringBuilder appendTo(final StringBuilder builder)
    {
        DecimalQtyDecoder writer = new DecimalQtyDecoder();
        writer.wrap(buffer, offset);

        return writer.appendTo(builder);
    }
}

```

## Methods

This file contains the following methods:

- `DecimalQtyDecoder()`
- `SBE()`
- `StringBuilder()`
- `appendTo()`
- `buffer()`
- `encodedLength()`
- `exponent()`
- `exponentEncodingLength()`
- `exponentEncodingOffset()`
- `exponentMaxValue()`
- `exponentMinValue()`
- `exponentNullValue()`
- `mantissa()`
- `mantissaEncodingLength()`
- `mantissaEncodingOffset()`
- `mantissaMaxValue()`
- `mantissaMinValue()`
- `mantissaNullValue()`
- `offset()`
- `toString()`
- `wrap()`

## Fields

- `0`
- `2147483647`
- `4`
- `ENCODED_LENGTH`
- `buffer`
- `offset`
- `this`
- `writer`

