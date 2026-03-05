# Write Smarter Terraform: Dynamically Provision Infrastructure with Meta-Arguments
Learn how Terraform meta-arguments like count, for_each, depends_on, and lifecycle help build flexible and scalable infrastructure.

## What are Terraform Meta-Arguments
Meta arguments are a class of arguments built into the Terraform Configuration language that control how Terraform creates and manages your infrastructure. You can use meta-arguments in any type of resource. You can also use most meta-arguments in `module` blocks.

Below are the list of available Meta-Arguments in Terraform
1. `depends_on`
2. `count`
3. `for_each`
4. `lifecycle`
5. `provider`
6. `providers`

## `depends_on` Meta-Argument
The `depends_on` meta-argument is very useful when we want to control the flow of terraform resource creation.
This meta-argument instructs Terraform to complete all the actions on the dependency object before performing the actions on the objects declaring the dependency.

Example: There is a scenario where we want to create an S3 bucket first before creating an EC2 instance, we can do something like below using `depends_on` meta argument

```hcl
# defining data block to fetch the latest AMI Id
data "aws_ami" "ubuntu" {
  most_recent = true
  owners = ["099720109477"]
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04*"]
  }
  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
  filter {
    name   = "root-device-type"
    values = ["ebs"]
  }
}

# creating a S3 bucket
resource "aws_s3_bucket" "bucket" {
  bucket = "my-bucket-05032026"
}

# creating a ec2 instance which depends on s3 bucket creation
resource "aws_instance" "ec2_server" {
  ami = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
  depends_on = [ aws_s3_bucket.bucket ]
}

```

Once we apply the configuration, we can see the resources are created successfully in the order we defined.

```bash
$ terraform apply -auto-approve
....
Plan: 2 to add, 0 to change, 0 to destroy.
aws_s3_bucket.bucket: Creating...
aws_s3_bucket.bucket: Creation complete after 7s [id=my-bucket-05032026]
aws_instance.ec2_server: Creating...
aws_instance.ec2_server: Still creating... [00m10s elapsed]
aws_instance.ec2_server: Creation complete after 17s [id=i-04e24969986a4749e]
```

## `count` Meta-Argument
By default, Terraform will create one object for each `resource`, `module` or `ephemeral` block. 
If we want to create multiple Infrastructure objects with same configuration without a sequence of blocks for each object, we can use `count` meta argument to create them dynamically.


**Example**: Suppose we want to create multiple IAM users in AWS.

```hcl
variable "iam_users" {
  type    = list(string)
  default = ["bob", "john", "alan"]

  # user account name validations
  validation {
    condition     = alltrue([for user in var.iam_users : length(user) > 2 && length(user) <= 20])
    error_message = "IAM user account name should contain at least 3 characters long"
  }
}

resource "aws_iam_user" "users" {
  count = length(var.iam_users)
  name  = var.iam_users[count.index]
  path  = "/users/"
}

output "iam_user_arns" {
  value = [for user in aws_iam_user.users : user.arn]
}

```

Once the configuration is applied, we can see that three users are created using a single resource block.

```bash
$ terraform apply -auto-approve
....

Plan: 3 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + iam_user_arns = [
      + (known after apply),
      + (known after apply),
      + (known after apply),
    ]
aws_iam_user.users[1]: Creating...
aws_iam_user.users[0]: Creating...
aws_iam_user.users[2]: Creating...
aws_iam_user.users[2]: Creation complete after 2s [id=alan]
aws_iam_user.users[1]: Creation complete after 2s [id=john]
aws_iam_user.users[0]: Creation complete after 2s [id=bob]

Apply complete! Resources: 3 added, 0 changed, 0 destroyed.

Outputs:

iam_user_arns = [
  "arn:aws:iam::781167327996:user/users/bob",
  "arn:aws:iam::781167327996:user/users/john",
  "arn:aws:iam::781167327996:user/users/alan",
]
```

## `for_each` Meta-Argument
The `for_each` meta-argument allows Terraform to create multiple instances of a resource dynamically using the same configuration, without repeating the configuration block for each resource.

**Example**: Suppose we want to create multiple IAM users in AWS.

```hcl
resource "aws_iam_user" "users2" {
  for_each = toset(var.iam_users)
  name     = "${each.value}"
  path     = "/users/"
}
```

Once the configuration is applied, we can see that three users are created using a single resource block.

```bash
$ terraform apply -auto-approve
Plan: 3 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + iam_user_arns = [
      + (known after apply),
      + (known after apply),
      + (known after apply),
    ]
aws_iam_user.users["bob"]: Creating...
aws_iam_user.users["alan"]: Creating...
aws_iam_user.users["john"]: Creating...
aws_iam_user.users["john"]: Creation complete after 1s [id=john-john]
aws_iam_user.users["bob"]: Creation complete after 1s [id=bob-bob]
aws_iam_user.users["alan"]: Creation complete after 1s [id=alan-alan]

Apply complete! Resources: 3 added, 0 changed, 0 destroyed.

Outputs:

iam_user_arns = [
  "arn:aws:iam::781167327996:user/users/alan-alan",
  "arn:aws:iam::781167327996:user/users/bob-bob",
  "arn:aws:iam::781167327996:user/users/john-john",
]
```

## `provider` Meta-Argument
By default, Terraform creates resources using the default provider configuration defined in the configuration file. However, Terraform also allows us to define multiple provider configurations and assign an alias to each one. This makes it possible to create resources in different regions of the same cloud provider or even manage resources across multiple cloud providers.

**Example**: Creating an EC2 instance in two AWS regions
```hcl
# defining providers
provider "aws" {
  region  = "us-east-1"
  profile = "default"
}

provider "aws" {
  alias   = "west"
  region  = "us-west-1"
  profile = "default"
}


# defining data block to fetch the AMI id
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04*"]
  }
  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
  filter {
    name   = "root-device-type"
    values = ["ebs"]
  }
}

resource "aws_instance" "ec2_server" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
  # depends_on = [ aws_s3_bucket.bucket ]
}

resource "aws_instance" "ec2_server_ap" {
  provider      = aws.ap
  instance_type = "t3.micro"
  ami           = data.aws_ami.ubuntu.id
}

```

Once the configuration is applied, we could see the ec2 instances are created in two different regions
```bash
$ terraform apply -auto-approve
...

Plan: 2 to add, 0 to change, 0 to destroy.
aws_instance.ec2_server_ap: Creating...
aws_instance.ec2_server: Creating...
aws_instance.ec2_server_ap: Still creating... [00m10s elapsed]
aws_instance.ec2_server: Still creating... [00m10s elapsed]
aws_instance.ec2_server_ap: Creation complete after 12s [id=i-0e3c9ee7e964abdd7]
aws_instance.ec2_server: Creation complete after 17s [id=i-0343da66e7ba8c98c]
```

## `providers` Meta-Argument
By default, when we use a child `module`, Terraform automatically uses the default provider configuration defined in the parent `module`. This means any resources created inside the child module will be provisioned using the same provider settings unless we explicitly override them.

The `providers` meta-argument inside the module block allows us to specify which provider configuration the module should use.

This is useful when deploying resources across multiple regions or accounts using the same module.

## `lifecycle` Meta-Argument
The `lifecycle` meta-argument allows us to control how Terraform manages a resource during its lifecycle, such as when the resource is created, updated, or destroyed.

By default, Terraform decides how to modify infrastructure when changes are made in the configuration. However, in some situations we may want to customize this behavior to avoid downtime or protect critical resources. This is where the lifecycle block becomes useful.

### Scenario
Imagine you have an AWS EC2 instance running a production application. If you modify certain parameters in the Terraform configuration, Terraform may need to destroy the existing instance and create a new one.

If Terraform destroys the instance first and then creates the new one, it could cause application downtime.

Using the lifecycle block, we can change this behavior and instruct Terraform to create the new resource first and then destroy the old one, ensuring minimal disruption.