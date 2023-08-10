# JSON Schema
JSON Schema provides various attributes that you can use to define the structure, format, and validation rules for JSON data. Here are some of the most commonly used schema attributes:

    type: Specifies the data type of a JSON value. Common types include "string", "number", "integer", "boolean", "object", and "array".

    properties: Defines the expected properties and their schemas for an object. Each property is specified as a key-value pair, where the key is the property name and the value is the schema definition.

    required: Lists the properties that must be present in an object. It's an array of strings representing required property names.

    additionalProperties: Specifies whether additional properties beyond those defined in properties are allowed in an object.

    items: Defines the schema for array items. It can be a single schema or an array of schemas, specifying the schema for each position in the array.

    minimum, maximum, exclusiveMinimum, exclusiveMaximum: Define numeric range constraints for numbers or integers.

    minLength, maxLength: Specify minimum and maximum string lengths.

    enum: Lists acceptable values for a property.

    format: Specifies a format that a string property should adhere to (e.g., "date", "email", "uri").

    pattern: Defines a regular expression pattern that a string property should match.

    dependencies: Specifies dependencies between properties, ensuring that certain properties are present when others are present.

    oneOf, allOf, anyOf: Define multiple schema alternatives. oneOf requires that exactly one schema is valid, allOf requires that all schemas are valid, and anyOf requires that at least one schema is valid.

    not: Specifies a schema that must not be valid for a property.

    default: Provides a default value for a property if it's missing.

    title, description: Provide human-readable descriptions for the schema.

    $ref: Allows referencing another schema by its URL or local reference.

# AVRO
pip install avro (python 3)
## AVRO SCHEMA
    type: Specifies the data type of the field, which can be one of the Avro primitive types (null, boolean, int, long, float, double, bytes, string) or complex types (record, enum, array, map, union, fixed).

    name: Specifies the name of the field or data type.

    namespace: Specifies the namespace for the field or data type.

    aliases: Defines an array of alternate names for a field or data type.

    fields: Defines an array of fields for a record data type.

    items: Specifies the data type of the elements in an array or map.

    symbols: Defines an array of symbols for an enum data type.

    size: Specifies the size of a fixed data type.

    default: Specifies a default value for a field.

    order: Defines the sort order for a bytes or string data type. Can be "ascending", "descending", or "ignore".

    logicalType: Specifies a logical type for a field, which can provide additional semantic meaning (e.g., "timestamp-millis").

    doc: Provides human-readable documentation for a field or data type.

    properties: Allows adding custom metadata to a field or data type.

## AVRO important methods
    avro.schema.parse(schema_json): Parses a JSON-formatted Avro schema and returns an Avro schema object. This method is used to create an Avro schema from a JSON string.

    avro.io.DatumWriter(schema): Creates a writer for Avro data using a specified schema. This class is used to serialize data into Avro format.

    avro.io.DatumReader(schema): Creates a reader for Avro data using a specified schema. This class is used to deserialize Avro data.

    avro.datafile.DataFileReader(file, reader): Creates a reader for Avro data files. It reads and deserializes Avro data from a file.

    avro.datafile.DataFileWriter(file, writer, schema): Creates a writer for Avro data files. It serializes and writes Avro data to a file.

    avro.io.BinaryEncoder(writer): Creates a binary encoder for serializing Avro data. It writes binary-encoded data to the specified output stream.

    avro.io.BinaryDecoder(reader): Creates a binary decoder for deserializing Avro data. It reads and decodes binary data from the specified input stream.

    avro.io.validate(schema, datum): Validates whether the given data conforms to the specified schema. Returns True if valid, False otherwise.