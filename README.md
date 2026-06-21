# AWS EC2 Bash Automation

A bash script that automates the creation of an AWS EC2 instance using the AWS CLI. It checks for (and installs, if missing) AWS CLI v2, launches an EC2 instance with your specified configuration, and waits until the instance reaches a `running` state.

## Features

- Checks if AWS CLI is installed; installs AWS CLI v2 automatically if it's missing
- Launches an EC2 instance with a custom name tag
- Polls instance status until it's fully running
- Simple, single-file bash script — no extra dependencies beyond AWS CLI

## Prerequisites

- An AWS account with permissions to launch EC2 instances
- AWS CLI configured with valid credentials (`aws configure`) — or let the script install it for you
- An existing **key pair**, **subnet**, and **security group** in your AWS account
- A Linux/Unix environment (tested on Ubuntu)

## Configuration

Before running the script, open `create_ec2.sh` and edit the variables inside the `main()` function to match your own AWS setup:

```bash
AMI_ID="ami-xxxxxxxxxxxxxxxxx"
INSTANCE_TYPE="t3.micro"
KEY_NAME="your-key-pair-name"
SUBNET_ID="subnet-xxxxxxxxxxxxxxxxx"
SECURITY_GROUP_IDS="sg-xxxxxxxxxxxxxxxxx"
INSTANCE_NAME="Your-Instance-Name"
```

> ⚠️ These values are specific to your AWS account/region. Using someone else's AMI ID, subnet, or security group will cause the script to fail.

## Usage

```bash
chmod +x create_ec2.sh
./create_ec2.sh
```

The script will:
1. Verify AWS CLI is installed (installs it if not)
2. Launch a new EC2 instance with your configured values
3. Wait and poll until the instance status is `running`
4. Print the instance ID once it's ready

## Notes

- Make sure your AWS credentials have `ec2:RunInstances` and `ec2:DescribeInstances` permissions at minimum.
- The script does not terminate or manage the instance after creation — use the AWS Console or AWS CLI separately for that.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
