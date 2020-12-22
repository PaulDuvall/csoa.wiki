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

### Add a new AWS Account to the AWS Organization

@todo

### Reset the Root Account Password

@todo


### View the Organization

@todo

