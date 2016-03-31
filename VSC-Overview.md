Virtustream Storage Cloud (VSC)

OVERVIEW
========

Virtustream Storage Cloud (VSC) allows users to store and
retrieve data via an Amazon S3-compatible API. The service can be
purchased and used directly through Virtustream, or used by partners to
“resell”, or integrate into other products and services as a cloud
storage backend.

This quick start guide will describe the following:

-   Basics of VSC

-   Object User operations

-   Reseller operations

VSC Basics
==============

Like Amazon S3, Virtustream Storage Cloud provides a virtually
unlimited global namespace, divided into “buckets”.

Buckets are the containers for objects. You can have one or more
buckets. For each bucket, you can control access (who can create,
delete, and list objects in the bucket), and choose the geographical
region where VSC will store the bucket and its contents.

VSC stores data as objects within these buckets. An object consists
of a file and any metadata that describes that file.

To store an object in VSC, you upload the file you want to store to
a bucket. When you upload a file, you can set permissions on the object
as well as any metadata.

You can create folders to group objects, and you can nest folders
(create folders within folders).

Within those buckets, data objects are stored as key/value pairs. Object
users authorize reads and writes to the object store by signing requests
with an “Access Key” corresponding to their username.

The Reseller API allows partners to create and manage object users and
their keys, and retrieve metering data about the buckets that those
object users create.

TENANCY MODEL
-------------

There are two types of users in the VSC tenancy model. The first is an
“object user”. This is the type of user that directly consumes storage
services and performs data path operations. An object user cannot create
tenant accounts or perform data path operations.

From the service’s point of view, all object users are equal, and can
create and populate buckets, set ACLs to share with other users, and so
on.

DIRECT CONSUMERS
----------------

Direct consumers of the VSC service who use only object users will be
billed directly by Virtustream.

In order to leverage the VSC service as a direct consumer, please
contact your Virtustream account manager to have object user credentials
supplied to you.

The second type of user is a “reseller”. A reseller creates an object
user or set of object users in the service for use by tenants or
secondary customers or services. A reseller can delete object users that
the reseller creates, as well as creating buckets and/or assigning
bucket ownership from one Object User to another.

BECOMING A RESELLER
-------------------

Please work with your Virtustream Cloud Services account manager to coordinate
the creation of your reseller account. The reseller API endpoint is
IP-restricted for an additional layer of security. As a result, the
source IP address or range for each reseller’s provisioning system must
be provided.

Resellers are billed for all usage of the service by object users
created by the reseller. End-users are not directly billed by VSC in
the reseller arrangement.

Metering data is available to resellers through the VSC Reseller API for
billing purposes.

TERMINOLOGY
-----------

**Data Path:** The REST API exposed to the end user of the service. This
API is compatible with the Amazon S3 API.

**Control Path:** The HTTPS endpoint of the Reseller API. This is only
accessible from specified reseller source IP addresses, and is never
presented to end-users.

**Reseller API:** The REST API exposed to Resellers. The provisioning
features are a compatible subset of the ViPR Object Data Control
Services API. The metering endpoints are specific to the Virtustream Storage
Cloud service.

**REST API / Interface:** The REST API is an HTTP interface to VSC.
Using REST, you use standard HTTP requests to create, fetch, and delete
buckets and objects.

You can use any toolkit that supports HTTP to use the REST API. You can
even use a browser to fetch objects, as long as they are anonymously
readable. The REST API uses the standard HTTP headers and status codes,
so that standard browsers and toolkits work as expected.

**Object user:** A single set of credentials, relating an alphanumeric
username to one or two service-generated secret keys. End-users of the
service use the secret key and their object username to sign data path
requests.

**Secret / Access key:** A secret key used to sign data path requests.
The account access keys provide full access to the VSC resources owned
by the account. The following is an example of an access keys:

• Access key ID (a 20-character, alphanumeric string). For example:
ABCDFGTGNEOO8EXAMPLE

**Bucket:** An S3-compatible keyspace for objects. An object user may
own more than one bucket, but each bucket can have only one object user
as its owner. Metering data is provided on a per-bucket basis.

**Object:** An object is a file that is stored within a bucket. An
object can be any kind of file: a text file, a photo, a video, etc. When
you add a file to VSC, you have the option of including metadata
with the file and setting permissions to control access to the file. 

ENDPOINTS
=========

| URL                               | REGION               | PURPOSE |
| --------------------------------- | -------------------- | ------------------------------ |
| os.emcrubicon.com                 | All Regions          | Control plane / Reseller API |
| s-us.objectstorage.io             | USA Region           | Data Plane |
| s-us-central-1.objectstorage.io   | USA Central Region   | Data Plane |
| s-us-west-2.objectstorage.io      | USA West Region      | Data Plane |
| s-eu.objectstorage.io             | EU Region            | Data Plane |
| s-eu-west-1.objectstorage.io      | EU West Region       | Data Plane |
| s-eu-east-2.objectstorage.io      | EU East Region       | Data Plane |


OBJECT USER OPERATIONS
----------------------

There are many ways to interact with the object storage via the S3 API. Please see
* [[The main page under "Object Storage Usage"|Home]]


RESELLER API
============

For a much more detailed description of the reseller API, as well as
developer notes and examples please see the Reseller API Guide. This
guide is available through your Virtustream VSC account manager.

Supported Reseller API commands are outlined within the table below:

| **Supported Command**                                | **Description** |
| ---------------------------------------------------- | ------------------------------------------------------------------ |
| *GET /login*                                         | HTTP Basic auth request to obtain auth token for accessing the API |
| *GET /logout*                                        | Log reseller out of API |
| GET /object/users                                    | List users |
| POST /object/users                                   | Create User |
| *GET /object/users/{userName}/info*                  | Get information about a specific user |
| *PUT /object/users/lock*                             | Lock/unlock a user |
| *GET /object/users/lock/{userName}*                  | Check whether a user is locked |
| POST /object/users/deactivate                        | Delete user |
| GET /object/user-secret-keys/{uid}                   | Get all secret keys for a user |
| POST /object/user-secret-keys/{uid}                  | Create secret key for a user |
| POST /object/user-secret-keys/{uid}/deactivate       | Delete secret key for a user |
| POST /object/bucket                                  | Creates a bucket that could be used by users to create objects. Includes "vpool" parameter used to specify replication group |
| *GET /object/bucket/{bucketName}/lock*               | Gets the lock information of the bucket |
| *PUT /object/bucket/{bucketName}/lock/{IsLocked}*    | Sets the lock status to "true" or "false" |
| POST /object/bucket/{bucketName}/owner               | Reassign Bucket Owner |
| *GET /v1/rcs/metering/info/buckets/{bucketname}*     | Get current data for a given bucket name |
| *GET /v1/rcs/metering/sample/buckets/{bucketname}*   | Get 1-hour sample data for a given bucket over a time period |
| *GET /v1/rcs/metering/info/buckets/*                 | Get current data for all buckets |
| *GET /v1/rcs/metering/sample/buckets/*               | Get 1-hour sample data for all buckets which changed during that sample |

USAGE NOTES
===========

-   When using the ViPR client SDK to contact the Virtustream VSC
    Reseller Endpoint, please select JSON as the serialization method.

-   Please use the DNS name of the Reseller API Endpoint provided by
    Virtustream Cloud Services. During site maintenance and other failover 
    events, the DNS response will be modified to point to an available
    provisioning server.

-   Object Users must be uniquely named, and since the service supports
    multiple resellers, it is possible that a requested username will
    be unavailable.

-   A reserved tag, “sid” can be set on object user creation. If set,
    the sid value will be included along with the bucket owner name in
    all metering query responses. This can be used to pass customer
    groupings for quick roll-up of bucket data.

-   Metering data is currently sampled hourly. The parameters on the
    metering sample endpoints can be used to aggregate data from
    multiple hours into one response.

-   The metering /info/ endpoints always return data as of the
    latest sample.

-   Historical Metering data is available for 35 days via the
    /sample/ endpoints.

-   When using the metering “sample” endpoints, the sample\_start\_time
    is inclusive of the specified value(compared with >= ), and the
    sample\_end\_time is exclusive (compared with > ). This allows
    you to use the previous sample\_end\_time as your
    sample\_start\_time in the next metering request safely.

### Rules For Bucket Naming

All bucket names must comply with DNS naming conventions. These
conventions are enforced in all regions. The rules for DNS-compliant
bucket names are:

-   Bucket names must be at least 3 and no more than 63 characters long.

-   Bucket names must be a series of one or more labels. Adjacent labels
    are separated by a single period (.). Bucket names can contain
    lowercase letters, numbers, and hyphens. Each label must start and
    end with a lowercase letter or a number.

-   Bucket names must not be formatted as an IP address
    (e.g., 192.168.5.4).

-   When using virtual hosted–style buckets with SSL, the SSL wild card
    certificate only matches buckets that do not contain periods. To
    work around this, use HTTP or write your own certificate
    verification logic, or use path-style bucket addressing.

The following examples are valid bucket names:

-   myemcbucket

-   my.emc.bucket

-   myemcbucket.1

The following examples are invalid bucket names:

| **Invalid Bucket Name**   | **Comment** |
| ------------------------- | ---------------------------------------------- |
| .myemcbucket              | Bucket name cannot start with a period (.). |
| myemcbucket.              | Bucket name cannot end with a period (.). |
| my..examplebucket         | There can be only one period between labels. |

Common Use Cases For VSC
============================

**Backup** **and** **Storage** – Provide data backup and storage
services for others.

**Application** **Hosting** – Provide services that deploy, install,
and manage web applications.

**Media** **Hosting** – Build a redundant, scalable, and highly
available infrastructure that hosts video, photo, or music uploads and
downloads.

**Software** **Delivery** – Host your software applications that
customers can download.