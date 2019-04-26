Welcome to the S3-for-Google-Apps-Script wiki!

## Memo:

for Test

```
function myFunction2() {  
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
  var r = service.getObject('mbpahjehehoaek', 'objectFoo', options);
  if (r !== content) {
    throw 'S3 object content does not match what was put in';
  }
  Logger.log('PASSED get object');
}
```
