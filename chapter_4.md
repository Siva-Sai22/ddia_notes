# Encoding and Evolution

Application inevitably change over time. Features are added or modified which also require a change to data that it stores. We should aim to build systems that make it easy to adapt (evolvability).

The data models have different ways of coping with this:

- Relational dbs assume all data in the database conforms to one schema although it can be changed (through migrations), there is exactly one schema in force at any point of time. 

- Schema-on-read dbs don't enforce a schema.

When a data format or schema changes, a corresponding change to application code often needs to happen and they cannot happen instantaneously

- In server-side application we can do **Rolling upgrade**: Deploying the new version to a few nodes at a time, checking whether it is running smoothly and gradually working through all the nodes. Deployment without service downtime, more frequent releases and better evolvability.

- With client-side applications it all depends on users.

Old and new versions can co-exist at the same time, we need to maintain compatibility in both directions:

- **Backward compatibility**: Newer code can read data written by older code. Easy to achieve as we know the structure of the old data.

- **Forward compatibility**: Older code can read data that was written by newer code. Trickier because it requires older to ignore additions made by the new version.

## Formats for Encoding Data

Programs usually work with data in two different representations:

1. In memory, data is kept in objects, structs, lists, hash tables, trees, etc. These data structures are optimized for efficient access and manipulation by the CPU (using pointers)

2. To write a data to a file or send it over a network, it must be encoded in some kind of self-contained sequence of bytes (JSON).

We need translation between the two representations. The translation from the in-memory repesentation to a byte sequence is called **encoding** (also known as serialization and marshalling) and the reverse is called **decoding** (parsing, deserialization, unmarshalling).

### Language-Specific Formats

Many have built-in support for encoding in-memory objects into byte sequences. These are convenient as they allow in-memory objects to be saved and restored with minimal additional code. However, the disadvantages are:

- The encoding is often tied to a particular programming language.

- In order to restore data in the same object types, the decoding process needs to be able to instantiate arbitrary classes. This leads to security issues like remote code execution.

- Versioning the data is often an afterthought in these libraries. Forward and backward compatibility is often neglected.

- Efficiency is also an afterthought.

### JSON, XML, and Binary Variants

These are standardized encodings. XML is often criticized for being too verbose and unnecessarily complicated. JSON's popularity is mainly due to its built-in web browser support and simplicity. CSV is another format but is less powerful.

These are all textual format which are somewhat human readable, but they have problems:

- Ambiguity around the encoding of numbers. In XML and CSV we can't distinguish between a number and string that happens to consist of digits. JSON distiguishes but not integer and floating-point. Integers greater than 2^53 cannot be exactly represented.

- JSON and XML have good support for unicode character strings but don't support binary strings (used in media, passwords, compressions). People get around by using Base64 encoding.

- There is optional schema support for both JSON and XML. These schema languages are powerful and difficult to learn and implement. Applications that dont use these have to hardcode appropriate encoding/decoding logic.

- CSV does not have any schema.

In the situations where people agree on what the format of the data is it doesn't matter how pretty/efficient the format is. The difficulty is getting different organizations to agree on anything outweighs most other concerns.

**Binary Encoding**:

For data that is used internally, there is less pressure to use a lowest-common-denominator (simple, most universally supported format that all participating devices, receivers can understand without special conversions) encoding format.

We can choose a format that is more compact and faster to parse. For large amount of data it can have a big impact.

- JSON is less verbose than XML.
- Binary encodings for JSON: BSON, MessagePack, BISON
- Binary encodings for XML: WBXML, Fast Infoset

### Thrift and Protocol Buffers

**Apache Thrift** and **Protocol Buffers (protobuf)** are binary encoding libraries. Both require a schema for any data that is encoded.

- Thrift: 
    ``` thrift
    struct Person {
        1: required string userName,
        2: optional i64 favoriteNumber,
        3: optional list<string> interests
    }
    ```
- Protobuf:
    ```protobuf
    message Person {
        required string user_name = 1;
        optional int64 favorite_number = 2;
        repeated string interests = 3;
    }
    ```

- Both come with a code generation tool that takes schema defined and produces classes that implement the schema in various languages which are used to encode and decode the data.

- Thrift has *BinaryProtocol* and *CompactProtocol*. The big difference is that there are no field names like in MessagePack. Instead they have field tags which are just numbers which also appear in schema definition.

- The CompactProtocol reduces the size further by packing field type and tag number into a single byte and using variable-length integers. The top bit indicates whether there are still more bytes to come.

- Protobuf uses encoding format similar to CompactProtocol.

- Field is marked optional/required only for runtime checks and make no difference in encoding decoding.

**Field tags and schema evolution**:

Encoded record is just the concatenation of its encoded fields. Each field is identified by a tag number and annotate with a datatype. If a field value is not set it is omitted. Field name can be changed but not field tag.

We can add new fields to the schema by providing a new tag number. 

- Forward Compatibility: If old code tries to read data, it doesn't recognize it and ignores it. The datatype annotation allows the parser to determine how many bytes to skip.

- Backward Compatibility: As long as each field has unique tag number the new code can always read the old data. The only exception is if we include the new field as required which will fail because old data doesn't have that field.

Removing a field is similar but the concerns reversed. We cannot remove a required field and can never use the same tag number again.

**Datatypes and schema evolution**:

Changing a datatype is possible but there is a risk that values will lose precision or get truncated. 

If 32 bit is changed to 64 bit, new code can easily read the old data but old code still reads only 32 bits and the number will be truncated.

- A property of protobuf is that it does not have a list or array datatype. It has repeated marker. This has a nice effect that it's okay to change optional field into repeated value. New code sees one or zero values from old data and old code sees only last value.

- Thrift has dedicated list datatype which doesn't have this advantage but supports nested lists.
