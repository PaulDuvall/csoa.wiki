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

