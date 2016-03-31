Examples of using the Python 'boto' module against VSC.
-------------------------------------------------------

*\[NOTE\] Much of this is taken from
http://boto.readthedocs.org/en/latest/s3\_tut.html*

**First thing we do with boto is create a connection, This will connect
to VSC 'US' geo endpoint.**

*\[NOTE\] Replace OBJECT\_USER and OBJECT\_USER\_SECRET\_KEY with your
object users credentials*

> ACCESS\_SERVER='s-us.objectstorage.io'
>
> ACCESS\_PORT=443
>
> ACCESS\_KEY=OBJECT\_USER
>
> ACCESS\_SECRET=OBJECT\_USER\_SECRET\_KEY
>
> from boto.s3.connection import S3Connection, OrdinaryCallingFormat
>
> from boto.s3.key import Key
>
> c = S3Connection(
>
> aws\_access\_key\_id=ACCESS\_KEY,
>
> aws\_secret\_access\_key=ACCESS\_SECRET,
>
> is\_secure=True,
>
> port=ACCESS\_PORT,
>
> host=ACCESS\_SERVER,
>
> calling\_format=OrdinaryCallingFormat())

**Next we can create a new bucket.**

*\[NOTE\] Bucket names are global across all of VSC, so you may get an
error if you create a bucket named something that someone else has
already made. So try to make sure you make the bucket with a unique
name.*

> new\_bucket=c.create\_bucket('this\_is\_a\_test\_bucket\_for\_ecs2-2015123')

**Later if you need to access the bucket you can:**

> new\_bucket=c.get\_bucket('this\_is\_a\_test\_bucket\_for\_ecs2-2015123')

**We can also list our current buckets.**

> buckets = c.get\_all\_buckets()
>
> print(str(buckets))

**Now we can store something in our new bucket, lets upload a file, on
our local system located at /tmp/1.5-meg-file.rand**

> k = Key(new\_bucket)
>
> k.key = 'This\_is\_my\_first\_uploaded\_file.txt'
>
> k.set\_contents\_from\_filename('/tmp/1.5-meg-file.rand')

**Lets list all of the keys (objects) in the bucket:**

> new\_bucket.get\_all\_keys()

**Lets try and download the file from our bucket to /tmp/downloaded**

> k = Key(new\_bucket)
>
> k.key = 'This\_is\_my\_first\_uploaded\_file.txt'
>
> k.get\_contents\_to\_filename('/tmp/downloaded')

**Delete our file we uploaded**

> k.delete()

**Delete our now empty bucket.**

*\[NOTE\] Buckets must be empty in order to delete*

> new\_bucket.delete()

Using the python console following the above instructions:
----------------------------------------------------------

Create the connection:

![](Use-boto-with-VSC/media/image1.png)

Create a new bucket:

![](Use-boto-with-VSC/media/image2.png)

List all buckets owned by my object user:

![](Use-boto-with-VSC/media/image3.png)

Make a new Key object and store a file in our new bucket (You can see
that the return of k.set\_contents\_from\_filename is the number of
bytes stored)

![](Use-boto-with-VSC/media/image4.png)

Lets now list all of the keys (objects) in our bucket

![](Use-boto-with-VSC/media/image5.png)

Lets download our object to /tmp/downloaded

![](Use-boto-with-VSC/media/image6.png)

Delete our object in our bucket

![](Use-boto-with-VSC/media/image7.png)

Delete our bucket now

![](Use-boto-with-VSC/media/image8.png)

Lastly lets list our buckets again to see that our
‘this\_is\_a\_test\_bucket\_for\_ecs2-2015123’ is really gone

![](Use-boto-with-VSC/media/image9.png)
