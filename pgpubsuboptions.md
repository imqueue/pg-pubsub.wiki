# Interface: PgPubSubOptions

Options accepted as option argument of PgPubSub constructor.
It extends `pg.ClientConfig` options, mostly because it is used to
construct PostgreSQL database connection, adding more properties required
to configure PgBubSub objects behavior.

## Hierarchy

* ClientConfig

  ↳ **PgPubSubOptions**

## Index

### Properties

* [acquireInterval](pgpubsuboptions#acquireinterval)
* [connectionString](pgpubsuboptions#optional-connectionstring)
* [database](pgpubsuboptions#optional-database)
* [filtered](pgpubsuboptions#filtered)
* [host](pgpubsuboptions#optional-host)
* [keepAlive](pgpubsuboptions#optional-keepalive)
* [keepAliveInitialDelayMillis](pgpubsuboptions#optional-keepaliveinitialdelaymillis)
* [password](pgpubsuboptions#optional-password)
* [pgClient](pgpubsuboptions#optional-pgclient)
* [port](pgpubsuboptions#optional-port)
* [query_timeout](pgpubsuboptions#optional-query_timeout)
* [retryDelay](pgpubsuboptions#retrydelay)
* [retryLimit](pgpubsuboptions#retrylimit)
* [singleListener](pgpubsuboptions#singlelistener)
* [ssl](pgpubsuboptions#optional-ssl)
* [statement_timeout](pgpubsuboptions#optional-statement_timeout)
* [stream](pgpubsuboptions#optional-stream)
* [user](pgpubsuboptions#optional-user)

## Properties

###  acquireInterval

• **acquireInterval**: *number*

*Defined in [src/types/PgPubSubOptions.ts:70](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/PgPubSubOptions.ts#L70)*

Time interval in milliseconds before `LISTEN` clients would re-try to
acquire channel locks. It works from one hand as connection keep-alive
periodical pings, from other hand adds additional level of reliability
for the cases when connection, which holds the lock has been suddenly
disconnected in a silent manner.

By default is set to `30000ms` (`30sec`). Please, assume this value
should be selected for a particular system with care of often acquire
lock hits and overall infrastructure reliability.

**`type`** {number}

___

### `Optional` connectionString

• **connectionString**? : *undefined | string*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:21

___

### `Optional` database

• **database**? : *undefined | string*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:17

___

###  filtered

• **filtered**: *boolean*

*Defined in [src/types/PgPubSubOptions.ts:87](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/PgPubSubOptions.ts#L87)*

If set to true, self emitted messages will be filtered on the connection.
By default is false.

**`type`** {boolean}

___

### `Optional` host

• **host**? : *undefined | string*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:20

___

### `Optional` keepAlive

• **keepAlive**? : *undefined | false | true*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:22

___

### `Optional` keepAliveInitialDelayMillis

• **keepAliveInitialDelayMillis**? : *undefined | number*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:27

___

### `Optional` password

• **password**? : *undefined | string*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:18

___

### `Optional` pgClient

• **pgClient**? : *Client*

*Defined in [src/types/PgPubSubOptions.ts:39](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/PgPubSubOptions.ts#L39)*

Existing PostgreSQL client connection (optional). Can be passed if
there is a need to re-use existing db connection from external code.
Otherwise it is required to bypass correct options to instantiate
new `pg.Client` connection properly.

**`type`** {Client}

___

### `Optional` port

• **port**? : *undefined | number*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:19

___

### `Optional` query_timeout

• **query_timeout**? : *undefined | number*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:26

___

###  retryDelay

• **retryDelay**: *number*

*Defined in [src/types/PgPubSubOptions.ts:46](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/PgPubSubOptions.ts#L46)*

Specifies delay in milliseconds between re-connection retries

**`type`** {number}

___

###  retryLimit

• **retryLimit**: *number*

*Defined in [src/types/PgPubSubOptions.ts:55](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/PgPubSubOptions.ts#L55)*

Specifies maximum number of re-connection retries to process, before
connection would be treated as broken (disconnected). By default
is set to infinite number of retries.

**`type`** {number}

___

###  singleListener

• **singleListener**: *boolean*

*Defined in [src/types/PgPubSubOptions.ts:79](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/PgPubSubOptions.ts#L79)*

Boolean flag, which turns off/on single listener mode. By default is
set to true, so instantiated PgPubSub connections will act using
inter-process locking mechanism.

**`type`** {boolean}

___

### `Optional` ssl

• **ssl**? : *boolean | ConnectionOptions*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:25

___

### `Optional` statement_timeout

• **statement_timeout**? : *false | number*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:24

___

### `Optional` stream

• **stream**? : *stream.Duplex*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:23

___

### `Optional` user

• **user**? : *undefined | string*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:16
