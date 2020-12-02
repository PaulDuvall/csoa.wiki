[Integrating AWS CloudFormation security tests with AWS Security Hub and AWS CodeBuild reports](https://aws.amazon.com/blogs/security/integrating-aws-cloudformation-security-tests-with-aws-security-hub-and-aws-codebuild-reports/)

[Automated Response and Remediation with AWS Security Hub](https://aws.amazon.com/blogs/security/automated-response-and-remediation-with-aws-security-hub/)


```
aws cloudformation create-stack --stack-name securityhub-detection --template-body file:///home/ec2-user/environment/tmp/cfn-security-scan-integration/main.yaml --parameters ParameterKey=CodeCommitUrl,ParameterValue=TBD ParameterKey=CodeCommitBranch,ParameterValue=TBD ParameterKey=CodeCommitBranch,ParameterValue=TBD  --capabilities CAPABILITY_NAMED_IAM CAPABILITY_AUTO_EXPAND --disable-rollback
```
==========

```
git clone https://github.com/PaulDuvall/cfn_nag_examples.git
cd cfn_nag_examples
```

```
aws codecommit create-repository --repository-name cfn_nag_examples --repository-description "CFN Nag Example Templates"
```

```
git init && git remote add AWSCodeCommit https://git-codecommit.us-east-1.amazonaws.com/v1/repos/cfn_nag_examples
```

```
git add *
git commit -am "Initialize the Sample CFN-NAG EXAMPLES repository"
git push AWSCodeCommit master
```

```
https://git-codecommit.us-east-1.amazonaws.com/v1/repos/cfn_nag_examples
```

# Resources

https://github.com/PaulDuvall/cfn_nag_examples

```
git clone https://github.com/aws-samples/cfn-security-scan-integration.git
```



