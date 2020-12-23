# Deploying Container Security Checks in a Pipeline

This demo is based on [Container DevSecOps with AWS CodePipeline using Hadolint and Anchore Engine](https://aws.amazon.com/blogs/containers/container-devsecops-with-aws-codepipeline-using-hadolint-and-anchore-engine/) published by AWS.

* Go to the [AWS Console](https://console.aws.amazon.com/console/home) and choose `us-east-2` in the Region selector. The demo only works in **us-east-2**.
* Go to the [AWS CloudShell Console](https://console.aws.amazon.com/cloudshell/home?region=us-east-2#) and enter the following commands:

```
git clone https://github.com/aws-samples/aws-container-devsecops-workshop.git
cd aws-container-devsecops-workshop
```

Now, run the commands to launch the CloudFormation stack.

```
aws cloudformation create-stack --stack-name csoa-7-docker --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND CAPABILITY_NAMED_IAM --disable-rollback --template-body file://container-devsecops-workshop.yml
```

* Go to the [AWS CloudFormation console](https://console.aws.amazon.com/cloudformation/). 

https://us-east-2.console.aws.amazon.com/codesuite/codepipeline/pipelines/container-devsecops-wksp-pipeline/view?region=us-east-2

Make changes https://container-devsecops.awssecworkshops.com/01-linting/

```
No lines are selected.
ignored: 
  - DL3000 
  - DL3025 
  - DL3002
  - DL3007
```

# Additional Resources

* [fargate-dev-workshop](https://github.com/aws-samples/amazon-ecs-fargate-workshop-dev-ops-data/tree/master/labs/fargate-dev-workshop)
* [aws-container-devsecops-workshop](https://container-devsecops.awssecworkshops.com/)
* [aws-container-devsecops-workshop](https://github.com/aws-samples/aws-container-devsecops-workshop)
* [integrating-security-testing-into-your-container-build-pipeline-sdd308-aws-reinforce-2019](https://www.slideshare.net/AmazonWebServices/integrating-security-testing-into-your-container-build-pipeline-sdd308-aws-reinforce-2019)