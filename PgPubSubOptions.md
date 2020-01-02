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

* [acquireInterval](PgPubSubOptions#acquireinterval)
* [connectionString](PgPubSubOptions#optional-connectionstring)
* [database](PgPubSubOptions#optional-database)
* [filtered](PgPubSubOptions#filtered)
* [host](PgPubSubOptions#optional-host)
* [keepAlive](PgPubSubOptions#optional-keepalive)
* [keepAliveInitialDelayMillis](PgPubSubOptions#optional-keepaliveinitialdelaymillis)
* [password](PgPubSubOptions#optional-password)
* [pgClient](PgPubSubOptions#optional-pgclient)
* [port](PgPubSubOptions#optional-port)
* [query_timeout](PgPubSubOptions#optional-query_timeout)
* [retryDelay](PgPubSubOptions#retrydelay)
* [retryLimit](PgPubSubOptions#retrylimit)
* [singleListener](PgPubSubOptions#singlelistener)
* [ssl](PgPubSubOptions#optional-ssl)
* [statement_timeout](PgPubSubOptions#optional-statement_timeout)
* [stream](PgPubSubOptions#optional-stream)
* [user](PgPubSubOptions#optional-user)

## Properties

###  acquireInterval

• **acquireInterval**: *number*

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

___

### `Optional` database

• **database**? : *undefined | string*

*Inherited from void*

___

###  filtered

• **filtered**: *boolean*

If set to true, self emitted messages (those which were sent using
`NOTIFY` on the same connection) will be filtered on this connection.
By default is false - means that connection will `LISTEN` to the
messages, which were notified on the same connection.

**`type`** {boolean}

___

### `Optional` host

• **host**? : *undefined | string*

*Inherited from void*

___

### `Optional` keepAlive

• **keepAlive**? : *undefined | false | true*

*Inherited from void*

___

### `Optional` keepAliveInitialDelayMillis

• **keepAliveInitialDelayMillis**? : *undefined | number*

*Inherited from void*

___

### `Optional` password

• **password**? : *undefined | string*

*Inherited from void*

___

### `Optional` pgClient

• **pgClient**? : *Client*

Existing PostgreSQL client connection (optional). Can be passed if
there is a need to re-use existing db connection from external code.
Otherwise it is required to bypass correct options to instantiate
new `pg.Client` connection properly.

**`type`** {Client}

___

### `Optional` port

• **port**? : *undefined | number*

*Inherited from void*

___

### `Optional` query_timeout

• **query_timeout**? : *undefined | number*

*Inherited from void*

___

###  retryDelay

• **retryDelay**: *number*

Specifies delay in milliseconds between re-connection retries

**`type`** {number}

___

###  retryLimit

• **retryLimit**: *number*

Specifies maximum number of re-connection retries to process, before
connection would be treated as broken (disconnected). By default
is set to infinite number of retries.

**`type`** {number}

___

###  singleListener

• **singleListener**: *boolean*

Boolean flag, which turns off/on single listener mode. By default is
set to true, so instantiated PgPubSub connections will act using
inter-process locking mechanism.

**`type`** {boolean}

___

### `Optional` ssl

• **ssl**? : *boolean | ConnectionOptions*

*Inherited from void*

___

### `Optional` statement_timeout

• **statement_timeout**? : *false | number*

*Inherited from void*

___

### `Optional` stream

• **stream**? : *stream.Duplex*

*Inherited from void*

___

### `Optional` user

• **user**? : *undefined | string*

*Inherited from void*
