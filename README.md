A comprehensive collection of reusable Terraform modules for AWS infrastructure provisioning. This repository provides modular, production-ready components to accelerate AWS cloud deployments.

├── acm/                    # AWS Certificate Manager
├── api-gateway/            # API Gateway configurations
├── cloudformation_stack/   # CloudFormation stack management
├── cloudwatch/            # CloudWatch monitoring (logs & streams)
├── cognito/               # Cognito user authentication
├── cw_events/             # CloudWatch Events
├── data-role/             # Data access roles
├── data-vpc-two-az/       # VPC data sources
├── documentdb/            # DocumentDB clusters
├── ebs_volume/            # EBS volume management
├── ec2/                   # EC2 instances
├── ecs/                   # Elastic Container Service
│   ├── ecr/               # Elastic Container Registry
│   └── ecr-image/         # ECR image management
├── eks/                   # Elastic Kubernetes Service
├── iam/                   # Identity and Access Management
├── kms/                   # Key Management Service
├── lambda/                # Lambda functions
├── loadbalancer/          # Application/Network Load Balancers
├── postgresql/            # PostgreSQL RDS instances
├── rds/                   # Relational Database Service
├── redis/                 # ElastiCache Redis
├── remote-state/          # Remote state management
├── route53/               # DNS management
├── s3/                    # S3 buckets and policies
├── secretsmanager/        # AWS Secrets Manager
├── securitygroup/         # Security groups
├── sns/                   # Simple Notification Service
├── sqs/                   # Simple Queue Service
├── tls-private-key/       # TLS private key generation
├── tls-self-signed-cert/  # Self-signed certificates
├── vpc-two-az/            # VPC with two availability zones
└── examples/              # Usage examples

🚀 Quick Start
Prerequisites
Terraform >= 0.12
AWS CLI configured
Appropriate AWS permissions
Basic VPC Setup

module "vpc" {
  source                  = "github.com/kalyanburramukku/terraform-modules/aws/vpc-two-az"
  region                  = "us-west-2"
  account_id              = "123456789012"
  vpc_cidr                = "10.0.0.0/16"
  environment             = "production"
  vpc_name                = "my-vpc"
  availability_zones      = ["us-west-2a", "us-west-2b"]
  subnets_cidrs = {
    public  = ["10.0.1.0/24", "10.0.2.0/24"]
    private = ["10.0.3.0/24", "10.0.4.0/24"]
  }
  # ... additional configuration
}
📋 Key Features
Container Services
ECS: Complete container orchestration with Fargate support
ECR: Container registry with lifecycle policies
EKS: Managed Kubernetes clusters
Compute & Storage
EC2: Virtual machines with customizable configurations
Lambda: Serverless function deployment
EBS: Persistent block storage
Networking & Security
VPC: Multi-AZ virtual private clouds
Load Balancers: Application and network load balancing
Security Groups: Firewall rules management
Route53: DNS and traffic routing
Data & Analytics
RDS: Managed relational databases (PostgreSQL, etc.)
DocumentDB: MongoDB-compatible database
Redis: In-memory caching
Monitoring & Management
CloudWatch: Comprehensive monitoring and logging
CloudWatch Events: Event-driven automation
SNS/SQS: Messaging and queuing services
🛠️ Usage Examples
ECS with Load Balancer
Lambda with CloudWatch Events
🔧 Module Standards
Each module follows consistent patterns:

Standardized variables: Common inputs like environment, region, account_id
Comprehensive outputs: Essential resource attributes exposed
Tag support: Consistent tagging across all resources
Documentation: README files with usage examples
📖 Documentation
Detailed documentation is available in each module's directory:

README.md - Container service examples
README.md - Serverless function setup
README.md - Load balancing configurations
README.md - Key management examples
🤝 Contributing
Follow the established module structure
Include comprehensive README documentation
Add usage examples in the examples directory
Ensure consistent variable naming conventions
Include appropriate resource tags
📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

🏷️ Tags
terraform aws infrastructure-as-code devops cloud iac modules aws-terraform infrastructure automation
