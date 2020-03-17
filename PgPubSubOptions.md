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
* [idle_in_transaction_session_timeout](PgPubSubOptions#optional-idle_in_transaction_session_timeout)
* [keepAlive](PgPubSubOptions#optional-keepalive)
* [keepAliveInitialDelayMillis](PgPubSubOptions#optional-keepaliveinitialdelaymillis)
* [parseInputDatesAsUTC](PgPubSubOptions#optional-parseinputdatesasutc)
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

___

### `Optional` connectionString

• **connectionString**? : *undefined | string*

*Inherited from [PgPubSubOptions](PgPubSubOptions).[connectionString](PgPubSubOptions.md#optional-connectionstring)*

___

### `Optional` database

• **database**? : *undefined | string*

*Inherited from [PgPubSubOptions](PgPubSubOptions).[database](PgPubSubOptions.md#optional-database)*

___

###  filtered

• **filtered**: *boolean*

If set to true, self emitted messages (those which were sent using
`NOTIFY` on the same connection) will be filtered on this connection.
By default is false - means that connection will `LISTEN` to the
messages, which were notified on the same connection.

___

### `Optional` host

• **host**? : *undefined | string*

*Inherited from [PgPubSubOptions](PgPubSubOptions).[host](PgPubSubOptions.md#optional-host)*

___

### `Optional` idle_in_transaction_session_timeout

• **idle_in_transaction_session_timeout**? : *undefined | number*

*Inherited from [PgPubSubOptions](PgPubSubOptions).[idle_in_transaction_session_timeout](PgPubSubOptions.md#optional-idle_in_transaction_session_timeout)*

___

### `Optional` keepAlive

• **keepAlive**? : *undefined | false | true*

*Inherited from [PgPubSubOptions](PgPubSubOptions).[keepAlive](PgPubSubOptions.md#optional-keepalive)*

___

### `Optional` keepAliveInitialDelayMillis

• **keepAliveInitialDelayMillis**? : *undefined | number*

*Inherited from [PgPubSubOptions](PgPubSubOptions).[keepAliveInitialDelayMillis](PgPubSubOptions.md#optional-keepaliveinitialdelaymillis)*

___

### `Optional` parseInputDatesAsUTC

• **parseInputDatesAsUTC**? : *undefined | false | true*

*Inherited from [PgPubSubOptions](PgPubSubOptions).[parseInputDatesAsUTC](PgPubSubOptions.md#optional-parseinputdatesasutc)*

___

### `Optional` password

• **password**? : *undefined | string*

*Inherited from [PgPubSubOptions](PgPubSubOptions).[password](PgPubSubOptions.md#optional-password)*

___

### `Optional` pgClient

• **pgClient**? : *Client*

Existing PostgreSQL client connection (optional). Can be passed if
there is a need to re-use existing db connection from external code.
Otherwise it is required to bypass correct options to instantiate
new `pg.Client` connection properly.

___

### `Optional` port

• **port**? : *undefined | number*

*Inherited from [PgPubSubOptions](PgPubSubOptions).[port](PgPubSubOptions.md#optional-port)*

___

### `Optional` query_timeout

• **query_timeout**? : *undefined | number*

*Inherited from [PgPubSubOptions](PgPubSubOptions).[query_timeout](PgPubSubOptions.md#optional-query_timeout)*

___

###  retryDelay

• **retryDelay**: *number*

Specifies delay in milliseconds between re-connection retries

___

###  retryLimit

• **retryLimit**: *number*

Specifies maximum number of re-connection retries to process, before
connection would be treated as broken (disconnected). By default
is set to infinite number of retries.

___

###  singleListener

• **singleListener**: *boolean*

Boolean flag, which turns off/on single listener mode. By default is
set to true, so instantiated PgPubSub connections will act using
inter-process locking mechanism.

___

### `Optional` ssl

• **ssl**? : *boolean | ConnectionOptions*

*Inherited from [PgPubSubOptions](PgPubSubOptions).[ssl](PgPubSubOptions.md#optional-ssl)*

___

### `Optional` statement_timeout

• **statement_timeout**? : *false | number*

*Inherited from [PgPubSubOptions](PgPubSubOptions).[statement_timeout](PgPubSubOptions.md#optional-statement_timeout)*

___

### `Optional` stream

• **stream**? : *stream.Duplex*

*Inherited from [PgPubSubOptions](PgPubSubOptions).[stream](PgPubSubOptions.md#optional-stream)*

___

### `Optional` user

• **user**? : *undefined | string*

*Inherited from [PgPubSubOptions](PgPubSubOptions).[user](PgPubSubOptions.md#optional-user)*
