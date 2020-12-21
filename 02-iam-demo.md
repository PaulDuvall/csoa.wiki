# Considerations
* [SaaS Identity and Isolation with Amazon Cognito on the AWS Cloud](https://github.com/aws-quickstart/saas-identity-cognito)


## Resources

[Unit testing IAM policies across multiple accounts](https://aws.amazon.com/blogs/devops/unit-testing-iam-policies-across-multiple-accounts/)
[Managing AWS Organizations using the open source org-formation tool — Part 1](https://aws.amazon.com/blogs/opensource/managing-aws-organizations-using-the-open-source-org-formation-tool-part-1/)



# Managing AWS Organizations using the open source org-formation too

## Install org-formation

```
npm i aws-organization-formation -g
```

## Initialize an organization.yml

```
org-formation init organization.yml --region us-east-1
```

## Make changes to the organization.yml

```
org-formation create-change-set organization.yml --change-set-name iot-acct-change-set
org-formation execute-change-set iot-acct-change-set --print-stack
```

