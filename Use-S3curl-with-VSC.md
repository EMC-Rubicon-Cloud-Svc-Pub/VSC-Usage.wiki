Examples of using s3curl with VSC
---------------------------------

*\[NOTE\] Much of this is taken from*
[***https://github.com/rtdp/s3curl***](https://github.com/rtdp/s3curl)
*There are also examples of commands here that return xml responses. A
tool like xml_pp helps to display the xml in a more readable format. If
you don't have xml_pp installed you can remove it from the command.*

*For more examples etc. see the official documentation mentioned above*

**Grab a copy of s3curl either from the source URL or like this:**

```
curl https://raw.githubusercontent.com/rtdp/s3curl/master/s3curl.pl > s3curl.pl
chmod u+rx s3curl.pl
```

**Add the VSC endpoints.**

Endpoints are:
```
s.objectstorage.io
s-us.objectstorage.io
s-us-west-2.objectstorage.io
s-us-central-1.objectstorage.io
s-eu.objectstorage.io
s-eu-west-1.objectstorage.io
s-eu-east-2.objectstorage.io
```

*\[NOTE\] using your favorite text editor look for the variable `my
@endpoints` so that the top of the file looks something like this:*

```perl
*\# begin customizing here\
my @endpoints = ( 's3.amazonaws.com',\
 's3-us-west-1.amazonaws.com',\
 's3-us-west-2.amazonaws.com',\
 's3-us-gov-west-1.amazonaws.com',\
 's3-eu-west-1.amazonaws.com',\
 's3-ap-southeast-1.amazonaws.com',\
 's3-ap-northeast-1.amazonaws.com',\
 's3-sa-east-1.amazonaws.com',\
 \#New VSC Endpoints\
 's.objectstorage.io',\
 's-us.objectstorage.io',\
 's-us-west-2.objectstorage.io',\
 's-us-central-1.objectstorage.io',\
 's-eu.objectstorage.io',\
 's-eu-west-1.objectstorage.io',\
 's-eu-east-2.objectstorage.io',\
\
);\
```

**You can now use s3curl.pl, to make things easier you can also create
file with your object user credentials in it.**

*\[NOTE\] This file should be in the same directory where you are
running s3curl*

```
vi .s3curl
```

**Paste you credentials into the file in the following format:**

```perl
%awsSecretAccessKeys = (\
    s3curl_demo =>; {\
        id =>; OBJECT_USER,\
        key =>; OBJECT_USER_SECRET_KEY,\
    },\
);
```

**Set permissions on file**
```
chmod 600 .s3curl
```

**Next lets Create a new bucket ('s3curl-test-bucket-091216')**

*\[NOTE\] bucket naming has restrictions as well as being aware that
bucket names have to globally unique across the entire system. So if
another customer creates a bucket with the name of 'test', that name
will be taken no one else can create a bucket with that name.*

```
./s3curl.pl --id=s3curl_demo --createBucket -- https://s-us.objectstorage.io/s3curl-test-bucket-091216
```

**Now lets list our buckets and you can see the new bucket**

```
./s3curl.pl --id=s3curl_demo -- https://s-us.objectstorage.io/ | xml_pp
```

**Now lets try uploading a file on our system at /tmp/1.5-meg-file.rand
to our new bucket with the key name of 1.5-meg-file.rand**

```
./s3curl.pl --id=s3curl_demo --put=/tmp/1.5-meg-file.rand -- https://s-us.objectstorage.io/s3curl-test-bucket-091216/1.5-meg-file.rand
```

**Next list all the keys in the bucket to see our new object**
```
./s3curl.pl --id=s3curl_demo  -- https://s-us.objectstorage.io/s3curl-test-bucket-091216 | xml_pp
```

**Now lets try and download our uploaded file**
```
./s3curl.pl --id=s3curl_demo  -- https://s-us.objectstorage.io/s3curl-test-bucket-091216/1.5-meg-file.rand > 1.5-meg-file.rand.new
```

**Now try and delete the uploaded file**
```
./s3curl.pl --id=s3curl_demo --delete -- https://s-us.objectstorage.io/s3curl-test-bucket-091216/1.5-meg-file.rand
```

**Lets delete our now bucket**
```
./s3curl.pl --id=s3curl_demo --delete --  https://s-us.objectstorage.io/s3curl-test-bucket-091216
```

**Lastly lets list out buckets and show that our bucket is really gone**
```
./s3curl.pl --id=s3curl_demo -- https://s-us.objectstorage.io/ | xml_pp
```

Terminal output of the above commands
-------------------------------------

![](Use-S3curl-with-VSC/media/image1.png)Create new bucket

List buckets to show new bucket

![](Use-S3curl-with-VSC/media/image2.png)

Upload a file to our new bucket

![](Use-S3curl-with-VSC/media/image3.png)

![](Use-S3curl-with-VSC/media/image4.png)List all keys in our bucket

Download our file and compare the contents to the original

![](Use-S3curl-with-VSC/media/image5.png)

Delete our file, and our bucket:

![](Use-S3curl-with-VSC/media/image6.png)

List our buckets to see that our bucket is indeed deleted

![](Use-S3curl-with-VSC/media/image7.png)
