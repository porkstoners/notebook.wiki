### Overview 

A reference guide for AWS CLI one liners for a variety of different AWS services 

## EC2 ## 

Display all ec2 instances with the state running

```
aws ec2 describe-instances --filter "Name=instance-state-name,Values=running" --output table
```

Return specific values for the instance 
```
aws ec2 describe-instances     --query 'Reservations[*].Instances[*].[InstanceId, ImageId, SubnetId, VpcId]'
```

## EC2 - AMI ##

Display all ami's that are owned by you

```
aws ec2 describe-images --owners self --query 'Images[*].[ImageId,Name]' --output table
```



## Direct Connect

Show details of a virtual interface 

```
aws directconnect describe-virtual-interfaces --ouput table 
'''

Show direct-connect gateway attachments

```
aws directconnect describe-direct-connect-gateway-attachments --direct-connect-gateway-id {direct-connect-gateway-id-string}
```


## AMI 

Create an AMI image from a running instance

```
aws ec2 create-image \
    --instance-id i-1234567890abcdef0 \
    --name "My server" \
    --description "An AMI for my server"
```

