# Interface: PgIpLockOptions

Options accepted by PgIpLock constructor.

## Hierarchy

* **PgIpLockOptions**

## Index

### Properties

* [acquireInterval](pgiplockoptions#acquireinterval)
* [logger](pgiplockoptions#logger)
* [pgClient](pgiplockoptions#pgclient)

## Properties

###  acquireInterval

• **acquireInterval**: *number*

Acquire re-try interval. See [PgPubSubOptions.acquireInterval](pgpubsuboptions#acquireinterval).

**`see`** PgPubSubOptions.acquireInterval

**`type`** {number}

___

###  logger

• **logger**: *[AnyLogger](anylogger)*

Logger to be used for log messages produced by lock instances. Any
logger which follows [AnyLogger](anylogger) interface is suitable.

**`type`** {AnyLogger}

___

###  pgClient

• **pgClient**: *[PgClient](pgclient)*

PostgreSQL database connection client instance of [PgClient](pgclient) interface.
Lock will not create connection itself, but await the connection client
to be provided explicitly.

**`type`** {PgClient}
