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

### Avro

Apache avro is also a binary encoding format. Avro also uses a schema to specify the structure of the data being encoded. It has two schema languages: **Avro IDL** for human editing, and one in **JSON** which is machine readable.

```java
record Person {
    string                 userName;
    union { null, long }   favoriteNumber = null;
    array<string>          interests;
}
```

```json
{
    "type": "record",
    "name": "Person",
    "fields": [
        {"name": "userName", "type": "string"},
        {"name": "favoriteNumber", "type": ["null", "long"], "default": null},
        {"name": "interests", "type": {"type": "array", "items": "string"}}
    ]
}
```

- There are no tag numbers in the schema. Thus its the most compact of all encodings.

- In the encoded byte sequence, there is nothing to identify fields or datatypes. It is just values (length prefix + value) concatenated together. An integer is encoded using a variable length encoding.

- To parse the data, go through the fields in the order they appear in the schema and use it to know the datatype of each field. We need exactly the same schema as the code that wrote the data.

**The writer's schema and the reader's schema**:

The key idea of Avro is that the writer's schema and reader's schema don't have to be the same, they only need to be compatible.

- Avro library resolves the differences by looking at the writer's schema and the reader's schema side by side and translating the data from writer's schema into the reader's schema.

- The schema resolution matches up the fields by field name, so no problem if they are in different order.

- If a field is present in writer's schema and is not there in reader's schema then it is ignored.

- If a field is present in reader's schema and is not there is writer's schema, it is filled with default value.

**Schema evolution rules**:

- Forward compatibility: New version of schema as writer and an old version of schema as reader

- Backward compatibility: New version of schema as reader and an old version as writer.

- For maintaining compatibility, only add or remove a field that has a default value.

- Null can be used as default value if it is one of the branches of the union in avro.

- Changing the datatype of a field is possible, provided avro can convert the type.

- Changing the name of the field is possible but tricky; the reader's schema can contain aliases for field names so it can match old writer's schema field names against the aliases. So, it is backward compatible but not forward.

- Similarly adding a branch to a union type is backward compatible but not forward.

**What is writer's schema?**

How does the reader know the writer's schema? We can't send the entire schema with every record which erases all the space savings.

1. Large files with lots of records:

    A common usecase, large file containing millions of records, all encoded with the same schema. The writer's schema can be included in the beginning or ending of the file.

2. Database with individually written records:

    Different records may have different writer's schema. A simple solution is to include a version number at the beginning of the encoded record and keep the list of schema can be stored in the database corresponding to the version number.

3. Sending records over a network:

    When two processes are communicating over a bidirectional network connection, they can negotiate the schema version on connection setup and then use that schema for lifetime of that connection.

**Dynamically generated schemas**:

Avro is friendlier to dynamically generated schemas. For example, if we have a relational database whose contents are to be dumped in a file:

- Generate the Avro schema for each table and then dump the records using this schema. Column name maps to field name in Avro.

- If the schema changes, run schema conversion everytime the dumping runs. The old reader's schema can be still matched with the new writer's schema as the fields are identified by name.

**Code generation and dynamically typed languages**:

- Code generation for the schemas is only of help in statically typed languages because it allows efficient in-memory structures to be used for decoded data and also allows type checking.

- In dynamically typed languages there is no point in generating code since there is no compile-time type checker to satisfy.

- If we have Avro's object container file, we can simply use Avro library and look at the data in the same way as we look at a JSON file. The file is *self-describing*.

### The Merits of Schemas

- Binary encodings can be much more compact than the various "binary JSON" variants, since they can omit the field names.

- The schema is a valuable form of documentation and because the schema is required for decoding, we can be sure that it is up to date.

- Keeping a data base of schemas allows us to check forward and backward compatibility of schema changes, before anything is deployed.

- For statically typed languages, the ability to generate code from the schema is useful, since it enables compile time type checking.

## Modes of Dataflow

Compatibility is a relationship between one process that encodes the data, and another process that decodes it. There are many ways data can flow from one process to another.

### Dataflow through databases

In a database, the process that writes to the database encodes the data, and the process that reads from the database decodes it.

- There may be a single process accessing the database, where backward compatibility is clearly necessary.

- Databases can be accessed by several different processes. Several instances of same service can also access at the same time. There can be a rolling deployment. This means a value may be written by a newer version and read by older version. Thus, forward compatibility is also required.

- Some fields unknown to older version might be lost due to the decoding and encoding of model objects from database. We have to take care of it.

**Different values written at different times**:

Data outlives code: New version of application may entirely replace the old version within a few minutes. But the five-year-old data will still be there, in original encoding.

Rewriting data into a new schema is possible but an expensive thing to do. So generally simpler changes such as adding a new column are allowed.

Thus schema evolution allows the entire database to appear as if it was encoded with a single schema even though underlying storage may contain records encoded with various historical versions of the schema.

**Archival Storage**:

If we take a snapshot of database time to time, for backup or for loading into a data warehouse, the data dump will typically be encoded using the latest schema.

As data dump is written in one go and is thereafter immutable formats like Avro object container file are a good fit. Also a good oppurtunity to encode the data in an analytics-friendly column-oriented format such as Parquet.

- Avro is optimized for getting data into storage.
- Parquet is optimized for getting useful information out of stored data.

### Dataflow Through Services: REST and RPC

When processes need to communicate over a network, there are different ways of arranging the communication. Most common is having two roles: *server and client*. 

- Servers expose API over the network, clients connect to the servers to make requests to that API. The API exposed by the server is known as a service.

- In case of web, the server's response is typically not HTML for displaying to a human but rather in a encoding that is convenient for further processing by the client-side application code (JSON). HTTP is used as the transport protocol, the API implemented is application specific, the client and server need to agree on it.

- The server can be client to other service (like database). This approach is often used to decompose a large application into smaller services by area of functionality. This is known as *service-oriented architecture (SOA)*, more commonly known as **microservices**.

- Services are similar to databases, they allow client to submit and query data. While databases allow arbitrary queries, services expose an application-specific API that only allows inputs and outputs that are predetermined by the business logic. This provides a degree of *encapsulation*.

- A key design goal of SOA is to make the application easier to change and maintain by making services independently deployable and evolvable. We should expect old and new versions of servers and clients running at the same time, so the data encoding must be compatible across versions.

**Web Services**:

When HTTP is used as the underlying protocol for talking to the service, it is called a web service. They can be used in different contexts other than web:

  1. A client application running on a user's device making requests to service over HTTP.
  2. One service making requests to another service owned by the same organization (middleware).
  3. One service making requests to another service owned by different organization.

There are two types of web services *REST* and *SOAP*:

  1. **REST**: 

  - REST is not a protocol but rather a design philosophy that builds upon the principles of HTTP. 
  - It emphasizes data formats using URLs for identifying resources and uses HTTP features for cache control, authentication and content-type negotiation. 
  - An API designed according to the principles of REST is RESTful

  2. **SOAP**:

  - SOAP is an XML based protocol for making network API requests.
  - Most commonly used on HTTP but aims to be independent of it and avoids its features.
  - Comes with complex multitude of standards that add various features.
  - Its API is described XML-based language called Web Services Description Language (WSDL). It enables code generation.