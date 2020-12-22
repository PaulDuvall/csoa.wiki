# Deploying AWS Organizations as Code through a Deployment Pipeline

This example is based on [Managing AWS Organizations using the open source org-formation tool — Part 2
](https://aws.amazon.com/blogs/opensource/managing-aws-organizations-using-the-open-source-org-formation-tool-part-2/).

## Enable AWS Organizations

@TODO

From your Cloud9 Terminal, run the following commands: 

## Install org-formation

```
npm i aws-organization-formation -g
```

## Provision a Deployment Pipeline for AWS Organizations

```
org-formation init-pipeline organization.yml --region us-east-1
```

### View Provisioned AWS Developer Tools

* [AWS CodeCommit](https://console.aws.amazon.com/codecommit/)
* [AWS CodePipeline](https://console.aws.amazon.com/codepipeline/)
* [AWS CodeBuild](https://console.aws.amazon.com/codebuild/)

### View the Organization

@todo

### Reset the Root Account Password

@todo

Go to [AWS Organizations](https://console.aws.amazon.com/organizations/)

## Make Changes to the AWS Organization

@todo - Make a code change to add a new AWS Account to the Organization




