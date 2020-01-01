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

*Defined in [src/types/PgIpLockOptions.ts:46](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/PgIpLockOptions.ts#L46)*

Acquire re-try interval. See [PgPubSubOptions.acquireInterval](pgpubsuboptions#acquireinterval).

**`see`** PgPubSubOptions.acquireInterval

**`type`** {number}

___

###  logger

• **logger**: *[AnyLogger](anylogger)*

*Defined in [src/types/PgIpLockOptions.ts:38](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/PgIpLockOptions.ts#L38)*

Logger to be used for log messages produced by lock instances. Any
logger which follows [AnyLogger](anylogger) interface is suitable.

**`type`** {AnyLogger}

___

###  pgClient

• **pgClient**: *[PgClient](pgclient)*

*Defined in [src/types/PgIpLockOptions.ts:30](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/PgIpLockOptions.ts#L30)*

PostgreSQL database connection client instance of [PgClient](pgclient) interface.
Lock will not create connection itself, but await the connection client
to be provided explicitly.

**`type`** {PgClient}
