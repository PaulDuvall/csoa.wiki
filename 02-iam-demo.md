# Deploying AWS Organizations as Code

This example is based on [Managing AWS Organizations using the open source org-formation tool — Part 1](https://aws.amazon.com/blogs/opensource/managing-aws-organizations-using-the-open-source-org-formation-tool-part-1/0).

From your Cloud9 Terminal, run the following commands: 

## Install org-formation

```
npm i aws-organization-formation -g
```

## Initialize an organization.yml

Create an `organization.yml` file:

```
touch organization.yml
```

Open the **organization.yml** file and insert the contents from [organization.yml](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson2-iam/organization.yml?token=AAMLKO464TTQORZ4IKARY7S75IZT4).

Save the file.

Run this command: 

```
org-formation init organization.yml --region us-east-1
```

## Make changes to the organization.yml

Run these commands: 

```
org-formation create-change-set organization.yml --change-set-name my-change-set
org-formation execute-change-set my-change-set --print-stack
```

