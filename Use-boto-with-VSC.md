Examples of using the Python 'boto' module against VSC.
-------------------------------------------------------

*\[NOTE\] Much of this is taken from
http://boto.readthedocs.org/en/latest/s3_tut.html*

**First thing we do with boto is create a connection, This will connect
to VSC 'US' geo endpoint.**

*\[NOTE\] Replace OBJECT_USER and OBJECT_USER_SECRET_KEY with your
object user's credentials*

```python
ACCESS_SERVER='s-us.objectstorage.io'
ACCESS_PORT=443
ACCESS_KEY=OBJECT_USER
ACCESS_SECRET=OBJECT_USER_SECRET_KEY

from boto.s3.connection import S3Connection, OrdinaryCallingFormat
from boto.s3.key import Key

c = S3Connection(
    aws_access_key_id=ACCESS_KEY,
    aws_secret_access_key=ACCESS_SECRET,
    is_secure=True,
    port=ACCESS_PORT,
    host=ACCESS_SERVER,
    calling_format=OrdinaryCallingFormat())
```
**Next we can create a new bucket.**

*\[NOTE\] Bucket names are global across all of VSC, so you may get an
error if you create a bucket named something that someone else has
already made. So try to make sure you make the bucket with a unique
name.*

```
new_bucket=c.create_bucket('this_is_a_test_bucket_for_ecs2-2015123')
```

**Later if you need to access the bucket you can:**

```
new_bucket=c.get_bucket('this_is_a_test_bucket_for_ecs2-2015123')
```

**We can also list our current buckets.**

```
buckets = c.get_all_buckets()
print(str(buckets))
```

**Now we can store something in our new bucket, lets upload a file, on
our local system located at /tmp/1.5-meg-file.rand**

```
k = Key(new_bucket)
k.key = 'This_is_my_first_uploaded_file.txt'
k.set_contents_from_filename('/tmp/1.5-meg-file.rand')
```
**Lets list all of the keys (objects) in the bucket:**

```
new_bucket.get_all_keys()
```

**Lets try and download the file from our bucket to /tmp/downloaded**

```
k = Key(new_bucket)
k.key = 'This_is_my_first_uploaded_file.txt'
k.get_contents_to_filename('/tmp/downloaded')
```

**Delete our file we uploaded**

```
k.delete()
```

**Delete our now empty bucket.**

*\[NOTE\] Buckets must be empty in order to delete*

```
new_bucket.delete()
```

Using the python console following the above instructions:
----------------------------------------------------------

Create the connection:

![](Use-boto-with-VSC/media/image1.png)

Create a new bucket:

![](Use-boto-with-VSC/media/image2.png)

List all buckets owned by my object user:

![](Use-boto-with-VSC/media/image3.png)

Make a new Key object and store a file in our new bucket (You can see
that the return of k.set_contents_from_filename is the number of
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
‘this_is_a_test_bucket_for_ecs2-2015123’ is really gone

![](Use-boto-with-VSC/media/image9.png)
