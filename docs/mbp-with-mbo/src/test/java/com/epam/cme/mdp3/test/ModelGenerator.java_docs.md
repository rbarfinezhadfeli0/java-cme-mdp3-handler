# ModelGenerator.java

## File Metadata
- **Path**: `mbp-with-mbo/src/test/java/com/epam/cme/mdp3/test/ModelGenerator.java`
- **Type**: .java file
- **Size**: 1,449 bytes
- **Lines**: 33

## Package
`com.epam.cme.mdp3.test`

## Classes
- `ModelGenerator`

## Overview

This file is part of the java-cme-mdp3-handler repository. It defines the `ModelGenerator` class. 

## Source Code

```java
package com.epam.cme.mdp3.test;
import uk.co.real_logic.sbe.SbeTool;
import uk.co.real_logic.sbe.ir.Ir;
import uk.co.real_logic.sbe.xml.IrGenerator;
import uk.co.real_logic.sbe.xml.MessageSchema;
import uk.co.real_logic.sbe.xml.ParserOptions;
import uk.co.real_logic.sbe.xml.XmlSchemaParser;

import java.io.InputStream;
import java.lang.reflect.Field;


public class ModelGenerator {
    public static final String TEMPLATE_NAME = "templates_FixBinary.xml";
    public static final String MODEL_OUTPUT_DIR = ".\\src\\test\\java";
    public static final String MODEL_PACKAGE = "com.epam.cme.mdp3.test.gen";

    public static void main(String[] args) throws Exception {
        ClassLoader classLoader = ModelGenerator.class.getClassLoader();
        System.setProperty(SbeTool.KEYWORD_APPEND_TOKEN, "1");
        try(InputStream templateStream = classLoader.getResourceAsStream(TEMPLATE_NAME)){
            final ParserOptions options = ParserOptions.builder().stopOnError(true).build();
            final MessageSchema schema = XmlSchemaParser.parse(templateStream, options);
            Field packageNameField = schema.getClass().getDeclaredField("packageName");
            packageNameField.setAccessible(true);
            packageNameField.set(schema, MODEL_PACKAGE);
            final IrGenerator irg = new IrGenerator();
            Ir ir = irg.generate(schema);
            SbeTool.generate(ir, MODEL_OUTPUT_DIR, "Java");
        }
    }
}

```

## Methods

This file contains the following methods:

- `IrGenerator()`
- `main()`

## Fields

- `MODEL_OUTPUT_DIR`
- `MODEL_PACKAGE`
- `TEMPLATE_NAME`
- `classLoader`
- `ir`
- `irg`
- `options`
- `packageNameField`
- `schema`
- `templateStream`

