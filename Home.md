Welcome to the S3-for-Google-Apps-Script wiki!

## Memo:

for Test

```
function myTest() {  
  Logger.log('START tests. should end with ALL TESTS PASSED.');
  var env            = getTestEnv();
  var service        = new S3(env.awsAccessKeyId, env.awsSecretKey);
  var objectName     = 'objectFoo';
  var blobObjectName = 'blobtest';
  var options        = {
    // logRequests:true
  };
  
  //put object into bucket
  var content = 'blah';
  service.putObject(bucketName_, objectName, content, options);
  Logger.log('PASSED put object');
  
  //get object
  var r = service.getObject('adadaws3jggkspg', 'objectFoo', options);
  if (r !== content) {
    throw 'S3 object content does not match what was put in';
  }
  Logger.log('PASSED get object');
  
  //put/get a Blob, to make sure deals w this OK
  var blob = UrlFetchApp.fetch('http://www.google.com').getBlob();
  service.putObject(bucketName_, blobObjectName, blob, options);
  var retrievedBlob = service.getObject(bucketName_, blobObjectName, options);
  if (!(retrievedBlob.getContentType() == blob.getContentType() && 
      retrievedBlob.getDataAsString() == blob.getDataAsString())) {
    throw 'test to set html Blob into S3 and retrieve it failed';
  }
  Logger.log('PASSED put/get Blob object');
  
  //getListOfObjectInBucket
  var list = service.getObjectNames('adadaws3jggkspg', '', {});
  Logger.log(list);
  
  //delete object
  service.deleteObject(bucketName_, "objectFoo");
```
