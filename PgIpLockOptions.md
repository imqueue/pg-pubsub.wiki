# Interface: PgIpLockOptions

Options accepted by PgIpLock constructor.

## Hierarchy

* **PgIpLockOptions**

## Index

### Properties

* [acquireInterval](PgIpLockOptions#acquireinterval)
* [logger](PgIpLockOptions#logger)
* [pgClient](PgIpLockOptions#pgclient)

## Properties

###  acquireInterval

• **acquireInterval**: *number*

Acquire re-try interval. See [PgPubSubOptions.acquireInterval](PgPubSubOptions#acquireinterval).

**`see`** PgPubSubOptions.acquireInterval

**`type`** {number}

___

###  logger

• **logger**: *[AnyLogger](AnyLogger)*

Logger to be used for log messages produced by lock instances. Any
logger which follows [AnyLogger](AnyLogger) interface is suitable.

**`type`** {AnyLogger}

___

###  pgClient

• **pgClient**: *[PgClient](PgClient)*

PostgreSQL database connection client instance of [PgClient](PgClient) interface.
Lock will not create connection itself, but await the connection client
to be provided explicitly.

**`type`** {PgClient}
