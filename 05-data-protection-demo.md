[Serving SSE-KMS encrypted content from S3 using CloudFront](https://aws.amazon.com/blogs/networking-and-content-delivery/serving-sse-kms-encrypted-content-from-s3-using-cloudfront/)

# Deploy a CloudFront distribution pointing to an S3 bucket with SSE-KMS enabled

```
touch csoa-5-cloudfront.yml
```

Open the **csoa-5-cloudfront.yml** file and insert the contents from [csoa-5-cloudfront.yml](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson5-data-protection/csoa-5-cloudfront.yml?token=AAMLKOYTML25F6FD2KT3G6272POQO).

# Add an object to the S3 bucket

```
touch index.html
```

Open the **index.html** file and insert the contents from [index.html](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson5-data-protection/index.html?token=AAMLKOYBQAL6KSSSHXYOJOS72POYU
).

# Create the Lambda@Edge function

1. Go to the [AWS Lambda console](https://console.aws.amazon.com/lambda/) in the **us-east-1** region and create a new function with the *Node.js 12 runtime*.
2. Choose **create a new execution role**, and select the **Basic Lambda@Edge permissions policy** template, then create the function.
3. Copy the following [code](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson5-data-protection/s3.js?token=AAMLKO2RXCZJI3YGP5YP4QC72POZ2) and paste it in the function using the embedded IDE in the Lambda console UI.
4. Finally, deploy this function to the CloudFront distribution for origin request events by clicking on the **Actions** menu, then the **Deploy to Lambda@Edge** option. Make sure that you use the distribution created by the CloudFormation stack. The origin request event is triggered every time CloudFront makes a request upstream to the origin, in this case S3.

# Test the solution

Wait for a couple of minutes until the distribution is deployed, and then test the object URL again. It should work now!