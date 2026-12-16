# **Serialization**

Serialization is the process of converting an in-memory object into a transferable or storable format.

This format can be:

* JSON
* XML
* YAML
* Binary
* Text

Purpose:

* Send over network
* Store in file/DB
* Cache (Redis)
* IPC communication

# **Deserialization**

Deserialization is the process of converting serialized data back into its original in-memory object.

Purpose:

* Read API request
* Read file
* Read DB
* Read Cache
* Receive network data

# **Serialization and Deserialization**

Serialization and Deserialization are processes used to convert data between in-memory objects and transferable storage/network formats.

Object → Serialize → Transfer/Store → Deserialize → Object

Serialization happens in Application layer (OSI Model)

### Why Application layer ?

Because serialization is:

* Language specific
* Protocol specific
* API specific

Presentation layer may do:

* Encoding (UTF-8)
* Compression (gzip)
* Encryption (TLS)

But serialization is an application layer concern.

It is used in:

* REST APIs
* gRPC
* Redis caching
* JWT tokens
* Message queues
* Database storage
* Sessions
* Microservices

# Serialization Standards

Serialization standards define how data is structured.

Text based serialization:

* JSON
* XML
* YAML
* CSV
* TOML

Binary serialization:

* Protocol Buffers (Protobuf)
* MessagePack
* Avro
* Thrift
* BSON
* CBOR

| Feature | Text (JSON / XML) | Binary |
| :---- | :---- | :---- |
| Readable | Yes | No |
| Size | Large | Small |
| Speed | Slower | Faster |
| Debugging | Easy | Hard |
| Performance | Low | High |
