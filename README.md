cat > README.md << 'EOF'
# Production-Ready AWS VPC Terraform Module 🏗️

> Born from needing a secure, reusable VPC setup across multiple projects

## 💡 The Story

After setting up VPCs manually through the AWS Console multiple times (and making mistakes each time), I decided to create a proper Terraform module.

This isn't just another VPC module - it's designed with:
- **Security first** (locked-down default SG, flow logs enabled)
- **Cost optimization** (single NAT gateway option)
- **High availability** (multi-AZ by default)
- **Production-ready** (proper tagging, monitoring)

## ✨ Features

- ✅ **Multi-AZ architecture** for high availability
- ✅ **Public & private subnets** with proper routing
- ✅ **NAT Gateway** (with single/multi-AZ options)
- ✅ **VPC Flow Logs** for network monitoring
- ✅ **Locked-down default security group**
- ✅ **Cost-optimized** (single NAT option saves ~$32/month per AZ)
- ✅ **Fully tagged** for resource management
- ✅ **Reusable** across environments

## 🏗️ Architecture
```
┌─────────────────────────────────────────────────────────┐
│                        VPC (10.0.0.0/16)                │
│                                                         │
│  ┌──────────────────────┐  ┌──────────────────────┐   │
│  │   AZ-1 (us-east-1a)  │  │   AZ-2 (us-east-1b)  │   │
│  │                      │  │                      │   │
│  │  ┌────────────────┐  │  │  ┌────────────────┐  │   │
│  │  │ Public Subnet  │  │  │  │ Public Subnet  │  │   │
│  │  │  10.0.1.0/24   │◄─┼──┼──┤  10.0.2.0/24   │  │   │
│  │  └────────┬───────┘  │  │  └────────┬───────┘  │   │
│  │           │          │  │           │          │   │
│  │      NAT Gateway     │  │           │          │   │
│  │           │          │  │           │          │   │
│  │  ┌────────▼───────┐  │  │  ┌────────▼───────┐  │   │
│  │  │ Private Subnet │  │  │  │ Private Subnet │  │   │
│  │  │  10.0.11.0/24  │  │  │  │  10.0.12.0/24  │  │   │
│  │  └────────────────┘  │  │  └────────────────┘  │   │
│  └──────────────────────┘  └──────────────────────┘   │
│                                                         │
│                  Internet Gateway                       │
└─────────────────────────────────────────────────────────┘
```

## 🚀 Quick Start

### 1. Use the module in your Terraform code
```hcl
module "vpc" {
  source = "github.com/rathichandar/terraform-vpc-module//modules/vpc"

  vpc_name           = "my-vpc"
  vpc_cidr           = "10.0.0.0/16"
  azs                = ["us-east-1a", "us-east-1b"]
  public_subnets     = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets    = ["10.0.11.0/24", "10.0.12.0/24"]
  enable_nat_gateway = true
  single_nat_gateway = true  # Cost optimization
  enable_flow_logs   = true
  environment        = "production"

  tags = {
    Project = "my-app"
  }
}
```

### 2. Run Terraform
```bash
terraform init
terraform plan
terraform apply
```

### 3. Access the outputs
```hcl
output "vpc_id" {
  value = module.vpc.vpc_id
}

output "public_subnets" {
  value = module.vpc.public_subnet_ids
}
```

## 💰 Cost Optimization

### Single NAT Gateway vs Multi-NAT
```
Single NAT (single_nat_gateway = true):
- 1 NAT Gateway: ~$32/month
- 1 Elastic IP: ~$3.60/month
- Total: ~$36/month

Multi-NAT (single_nat_gateway = false, 3 AZs):
- 3 NAT Gateways: ~$96/month
- 3 Elastic IPs: ~$11/month
- Total: ~$107/month

Savings with single NAT: $71/month ($852/year)
```

**Trade-off**: Single NAT = lower cost, but if that AZ fails, private subnets in other AZs lose internet access.

**Recommendation**:
- Dev/Staging: Use single NAT
- Production: Consider multi-NAT for HA

## 📊 Module Inputs

| Variable | Description | Type | Default | Required |
|----------|-------------|------|---------|----------|
| `vpc_name` | Name tag for VPC | `string` | - | yes |
| `vpc_cidr` | CIDR block for VPC | `string` | `10.0.0.0/16` | no |
| `azs` | Availability zones | `list(string)` | - | yes |
| `public_subnets` | Public subnet CIDRs | `list(string)` | - | yes |
| `private_subnets` | Private subnet CIDRs | `list(string)` | - | yes |
| `enable_nat_gateway` | Enable NAT Gateway | `bool` | `true` | no |
| `single_nat_gateway` | Use single NAT (cost optimization) | `bool` | `true` | no |
| `enable_flow_logs` | Enable VPC Flow Logs | `bool` | `true` | no |
| `environment` | Environment (dev/staging/prod) | `string` | - | yes |
| `tags` | Additional tags | `map(string)` | `{}` | no |

## 📤 Module Outputs

| Output | Description |
|--------|-------------|
| `vpc_id` | VPC ID |
| `vpc_cidr_block` | VPC CIDR block |
| `public_subnet_ids` | List of public subnet IDs |
| `private_subnet_ids` | List of private subnet IDs |
| `nat_gateway_ids` | List of NAT Gateway IDs |
| `internet_gateway_id` | Internet Gateway ID |
| `public_route_table_id` | Public route table ID |
| `private_route_table_ids` | Private route table IDs |

## 🔐 Security Features

1. **Default SG Locked Down**: No ingress rules by default
2. **VPC Flow Logs**: Network traffic monitoring enabled
3. **Private Subnets**: Resources isolated from internet by default
4. **Separate Route Tables**: Public/private traffic separation

## 🧪 Testing the Module
```bash
cd examples/
cp terraform.tfvars.example terraform.tfvars

# Edit terraform.tfvars with your values
vim terraform.tfvars

# Initialize and plan
terraform init
terraform plan

# Apply (creates real resources - will cost money!)
terraform apply

# Clean up
terraform destroy
```

## 📈 Real-World Usage

This module is designed for:
- **Multi-environment setups** (dev, staging, prod)
- **Microservices architectures** (ECS, EKS, Lambda)
- **Applications requiring HA** (multi-AZ deployment)
- **Security-conscious deployments** (locked-down defaults)

## 🗺️ Roadmap

- [ ] Add VPC endpoints for S3/DynamoDB (cost savings)
- [ ] Network ACLs support
- [ ] Transit Gateway integration
- [ ] IPv6 support
- [ ] VPN Gateway option
- [ ] Automated subnet calculator

## 🤝 Contributing

Improvements welcome! Open an issue or PR.

## 👨‍💻 Author

**Chandar Rathi**  
DevOps Engineer | Infrastructure as Code

Built this after manually creating VPCs one too many times.

- LinkedIn: [linkedin.com/in/chandar-rathi]
- GitHub: [@rathichandar](https://github.com/rathichandar)
- Email: chandarrathi07@gmail.com

## 📄 License

MIT License - Use freely!

---

⭐ If this module saved you time, give it a star!

**Day 2 of 100 Days of DevOps** - Building infrastructure that scales
EOF