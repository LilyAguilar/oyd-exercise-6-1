# Exercise 6.1 - VPC Network Isolation

## Repository structure

- [provider.tf](./provider.tf)
- [variables.tf](./variables.tf)
- [main.tf](./main.tf)
- [outputs.tf](./outputs.tf)
- [terraform.tfvars](./terraform.tfvars)
- [README.md](./README.md)
- evidence/
    - [state-list.txt](./evidence/state-list.txt)
    - [outputs.txt](./evidence/outputs.txt)

## Evidence

### terraform state list
```text
aws_internet_gateway.main
aws_route_table.public
aws_route_table_association.public[0]
aws_route_table_association.public[1]
aws_security_group.app_sg
aws_security_group.web_sg
aws_subnet.private[0]
aws_subnet.private[1]
aws_subnet.public[0]
aws_subnet.public[1]
aws_vpc.main
```

### terraform output
```text
app_sg_id = "sg-026f4f1780068717c"
private_subnet_ids = [
  "subnet-09a29f2be9f8c653d",
  "subnet-037d4a1028dff131c",
]
public_subnet_ids = [
  "subnet-01a718328e3888452",
  "subnet-0f7230c70a9b75c05",
]
vpc_id = "vpc-05a73b261006fb6d3"
web_sg_id = "sg-0e68e97aba250bde3"
```
