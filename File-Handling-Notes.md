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



# Parquet

Common methods and operations:
    Reading and Writing:
        pyarrow.parquet.read_table: Read a Parquet file into an Arrow table.
        pyarrow.parquet.write_table: Write an Arrow table to a Parquet file.

    Schema Manipulation:
        pyarrow.schema: Define and work with Parquet schemas.
        pyarrow.Schema: Create a schema object.
        pyarrow.Field: Define fields within a schema.

    Conversion:
        pa.Table.from_pandas: Convert a pandas DataFrame to an Arrow table.
        table.to_pandas(): Convert an Arrow table to a pandas DataFrame.

    Data Querying:
        table.column(column_name): Access a specific column from an Arrow table.
        table.select(column_names): Select specific columns from an Arrow table.
        table.filter(predicate): Filter rows based on a condition.

    Columnar Operations:
        pa.compute.func: Perform various columnar computations like sum, mean, min, max, etc.
        pa.concat_tables: Concatenate multiple tables horizontally.

    Compression and Encoding:
        parquet.ParquetWriter: Control compression and encoding settings during Parquet writing.
        pyarrow.parquet.compress: Compress an Arrow table using different compression algorithms.

    Metadata and Properties:
        table.schema: Access the schema of an Arrow table.
        pyarrow.field: Define properties and metadata for fields within a schema.

    Partitioning:
        pyarrow.parquet.partitioning: Define partitioning schemes for Parquet datasets.
        pyarrow.dataset.partitioning: Partition datasets using defined schemes.

    Row Groups and Chunks:
        pyarrow.parquet.ParquetFile: Access metadata about Parquet files, including row group information.
        table.to_batches(chunksize): Convert an Arrow table to a sequence of record batches (chunks).

    File and Path Handling:
        pyarrow.fs.FileSystem: Access and manipulate the filesystem for Parquet file operations.
        pyarrow.fs.localfs: Access the local filesystem.
        pyarrow.fs.hdfs: Access Hadoop Distributed FileSystem (HDFS).

    Partition Discovery:
        pyarrow.dataset.partitioning: Automatically discover partitioning information in Parquet datasets.

    Predicates and Filters:
        pyarrow.parquet.ParquetDataset: Read a directory of Parquet files and apply predicates.



Default Methods and Important Concepts:

    Columnar Storage: Parquet files store data in a columnar format, which groups similar data together for better compression and query performance.

    Schema Evolution: Parquet supports schema evolution, allowing you to modify the schema of your data over time without breaking compatibility.

    Compression: Parquet employs various compression techniques to reduce file sizes, leading to efficient storage and faster data access.

    Predicate Pushdown: Some query engines can take advantage of predicate pushdown, which skips unnecessary columns or rows during data retrieval.

    Nested Data: Parquet supports complex data types like arrays and structs, enabling storage of hierarchical or nested data structures.

    Metadata: Parquet files contain metadata that describes the schema and encoding used, making it self-descriptive and easy to interpret.

    Splitting and Merging: Parquet files can be split into smaller pieces for parallel processing and efficiently merged together.