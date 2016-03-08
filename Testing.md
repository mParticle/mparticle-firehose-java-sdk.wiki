### Registration Testing

Prior to deployment, please send mParticle the JSON result of your registration response. There are several ways to easily acquire the JSON:

#### Unit tests in the sample project

The latest Firehose Sample integration includes a unit test which will output the result of your registration function. See the [Sample Firehose Integration README](https://github.com/mParticle/firehose-sample#registration-json) for more information. This is the quickest way to verify the contents of your module registration.

#### Manually send in a registration request via the AWS console

If you're unable to run the unit tests, you may also deploy your function to AWS and then use this sample JSON ([also available here](https://github.com/mParticle/mparticle-sdk-java/blob/master/mparticle-sdk-java-samples/json/ModuleRegistrationRequest.json)) as a test event within the AWS console:

```json
{
   "type":"module_registration_request",
   "id":"76e558fa-f456-437c-bb81-e658f75a7bd9",
   "timestamp_ms":1446250094767
}
```


### Additional Unit Testing

In order to ensure that your lambda function works correctly, we recommend unit testing prior to deployment. Unit testing is quicker and easier than manually sending in JSON to your lambda function via AWS.

* [Reference the sample project for how to perform unit testing](https://github.com/mParticle/lambda-extension-sample)
* [Reference the Iterable lambda-function for a real life example of a unit-tested project](https://github.com/mParticle/lambda-iterable)

### Integration Testing

You can send JSON messages manually into your lambda function via the AWS-lambda console. 

[See here for sample JSON that you can use](https://github.com/mParticle/mparticle-sdk-java/tree/master/mparticle-sdk-java-samples/json).