# Terraform Project Creation: Step-by-Step Guide

## Overview
This guide shows you the **exact order** to create Terraform files and explains what each file does.

---

## Step 1: Create `.gitignore` (FIRST!)

**Why first?** Prevents accidentally committing sensitive files (state files, secrets) to git.

### File: `.gitignore`

```gitignore
# Terraform
*.tfstate
*.tfstate.*
.terraform/
.terraform.lock.hcl
terraform.tfstate.d/
*.tfvars
!terraform.tfvars
!prod.tfvars

# Lambda packages
lambda-deployment.zip
lambda-package/

# Environment files
.env
.env.*

# Node
node_modules/
out/
.next/

# Python
__pycache__/
*.pyc
.venv/
uv.lock

# IDE
.vscode/
.idea/
*.swp
.DS_Store
```

**Explanation:**
- `*.tfstate*` - State files contain sensitive data and should NEVER be committed
- `.terraform/` - Provider plugins (can be regenerated)
- `*.tfvars` - Variable files may contain secrets (but we allow `terraform.tfvars` and `prod.tfvars` with `!`)
- Other entries ignore build artifacts and IDE files

---

## Step 2: Create `versions.tf` (Provider Configuration)

**Why second?** Defines which cloud provider and version you'll use. Terraform needs this before anything else.

### File: `versions.tf`

```hcl
terraform {
  required_version = ">= 1.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  # Uses AWS CLI configuration (aws configure)
}

provider "aws" {
  alias  = "us_east_1"
  region = "us-east-1"
}
```

**Explanation:**
- `terraform {}` block: Sets minimum Terraform version and required providers
- `required_providers`: Declares AWS provider from HashiCorp, version ~> 6.0 (means >= 6.0, < 7.0)
- First `provider "aws"`: Default provider uses your AWS CLI credentials (`aws configure`)
- Second `provider "aws"` with alias: Special provider for us-east-1 region (needed for CloudFront SSL certificates - ACM requires us-east-1)

**Key concept:** Providers are plugins that let Terraform talk to cloud APIs.

---

## Step 3: Create `variables.tf` (Input Parameters)

**Why third?** Defines what can be customized. Think of it as function parameters.

### File: `variables.tf`

```hcl
variable "project_name" {
  description = "Name prefix for all resources"
  type        = string
  validation {
    condition     = can(regex("^[a-z0-9-]+$", var.project_name))
    error_message = "Project name must contain only lowercase letters, numbers, and hyphens."
  }
}

variable "environment" {
  description = "Environment name (dev, test, prod)"
  type        = string
  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "Environment must be one of: dev, test, prod."
  }
}

variable "bedrock_model_id" {
  description = "Bedrock model ID"
  type        = string
  default     = "amazon.nova-micro-v1:0"
}

variable "lambda_timeout" {
  description = "Lambda function timeout in seconds"
  type        = number
  default     = 60
}

variable "api_throttle_burst_limit" {
  description = "API Gateway throttle burst limit"
  type        = number
  default     = 10
}

variable "api_throttle_rate_limit" {
  description = "API Gateway throttle rate limit"
  type        = number
  default     = 5
}

variable "use_custom_domain" {
  description = "Attach a custom domain to CloudFront"
  type        = bool
  default     = false
}

variable "root_domain" {
  description = "Apex domain name, e.g. mydomain.com"
  type        = string
  default     = ""
}
```

**Explanation:**
- **Structure:** Each variable has:
  - `description`: What it's for (documentation)
  - `type`: Data type (string, number, bool, list, map, object)
  - `default`: Optional default value (if not provided in .tfvars)
  - `validation`: Optional rules to validate input

- **Variable types:**
  - `string`: Text values
  - `number`: Numeric values
  - `bool`: true/false

- **Validation blocks:** Enforce rules (e.g., project_name must be lowercase alphanumeric)

- **Usage:** Variables are referenced as `var.variable_name` in other files

**Key concept:** Variables make your Terraform reusable across environments (dev/staging/prod).

---

## Step 4: Create `terraform.tfvars` (Variable Values)

**Why fourth?** Provides actual values for variables. This is where you set your project-specific config.

### File: `terraform.tfvars`

```hcl
project_name             = "twin"
environment              = "dev"
bedrock_model_id         = "amazon.nova-micro-v1:0"
lambda_timeout           = 60
api_throttle_burst_limit = 10
api_throttle_rate_limit  = 5
use_custom_domain        = false
root_domain              = ""
```

**Explanation:**
- **Purpose:** Assigns values to variables defined in `variables.tf`
- **Format:** `variable_name = value` (no quotes for numbers/bools, quotes for strings)
- **Environment-specific:** You might have:
  - `terraform.tfvars` (dev)
  - `prod.tfvars` (production)
  - `staging.tfvars` (staging)

- **Usage:** Terraform automatically loads `terraform.tfvars`. For other files:
  ```bash
  terraform apply -var-file=prod.tfvars
  ```

**Key concept:** `.tfvars` files separate configuration from code, making it easy to manage multiple environments.

---

## Step 5: Create `main.tf` (Resource Definitions)

**Why fifth?** This is where you define actual infrastructure. Needs variables and providers first.

### File: `main.tf` (Structure Overview)

```hcl
# 1. DATA SOURCES - Read existing AWS information
data "aws_caller_identity" "current" {}

# 2. LOCALS - Computed values used throughout
locals {
  name_prefix = "${var.project_name}-${var.environment}"
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}

# 3. RESOURCES - The actual infrastructure you create
resource "aws_s3_bucket" "memory" {
  bucket = "${local.name_prefix}-memory-${data.aws_caller_identity.current.account_id}"
  tags   = local.common_tags
}

# ... more resources ...
```

**Explanation of Components:**

#### A. Data Sources (Lines 1-2)
```hcl
data "aws_caller_identity" "current" {}
```
- **Purpose:** Reads existing AWS information (doesn't create anything)
- **This example:** Gets your AWS account ID
- **Usage:** `data.aws_caller_identity.current.account_id`

#### B. Locals Block (Lines 4-17)
```hcl
locals {
  aliases = var.use_custom_domain && var.root_domain != "" ? [
    var.root_domain,
    "www.${var.root_domain}"
  ] : []

  name_prefix = "${var.project_name}-${var.environment}"

  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}
```
- **Purpose:** Computed values used multiple times (DRY principle)
- **Conditional logic:** `condition ? true_value : false_value` (ternary operator)
- **String interpolation:** `"${var.project_name}-${var.environment}"` combines strings
- **Usage:** `local.name_prefix`, `local.common_tags`

#### C. Resources (The actual infrastructure)

**Example: S3 Bucket**
```hcl
resource "aws_s3_bucket" "memory" {
  bucket = "${local.name_prefix}-memory-${data.aws_caller_identity.current.account_id}"
  tags   = local.common_tags
}
```
- **Structure:** `resource "provider_resource_type" "local_name" { ... }`
- **Resource type:** `aws_s3_bucket` (AWS S3 bucket)
- **Local name:** `memory` (how you reference it: `aws_s3_bucket.memory`)
- **Attributes:** `bucket` (name), `tags` (metadata)
- **References:** Uses `local.name_prefix` and `data.aws_caller_identity.current.account_id`

**Example: Resource with Dependencies**
```hcl
resource "aws_s3_bucket_public_access_block" "memory" {
  bucket = aws_s3_bucket.memory.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```
- **Dependency:** References `aws_s3_bucket.memory.id`
- **Terraform automatically:** Creates bucket first, then public access block
- **Attribute reference:** `resource_type.local_name.attribute`

**Example: Conditional Resource**
```hcl
resource "aws_acm_certificate" "site" {
  count                     = var.use_custom_domain ? 1 : 0
  provider                  = aws.us_east_1
  domain_name               = var.root_domain
  subject_alternative_names = ["www.${var.root_domain}"]
  validation_method         = "DNS"
  lifecycle { create_before_destroy = true }
  tags = local.common_tags
}
```
- **Conditional creation:** `count = var.use_custom_domain ? 1 : 0`
  - If `true`: Creates 1 resource
  - If `false`: Creates 0 resources (doesn't create it)
- **Provider alias:** `provider = aws.us_east_1` (uses the us-east-1 provider)
- **Lifecycle:** `create_before_destroy` prevents downtime during updates
- **Access:** When using count, reference as `aws_acm_certificate.site[0]` (index 0)

**Key concepts:**
- **Resources create infrastructure**
- **Dependencies are automatic** (Terraform figures out order)
- **Use `depends_on`** for explicit dependencies when needed
- **Count/for_each** for conditional or multiple resources

---

## Step 6: Create `outputs.tf` (Expose Values)

**Why last?** Outputs reference resources, so resources must be defined first.

### File: `outputs.tf`

```hcl
output "api_gateway_url" {
  description = "URL of the API Gateway"
  value       = aws_apigatewayv2_api.main.api_endpoint
}

output "cloudfront_url" {
  description = "URL of the CloudFront distribution"
  value       = "https://${aws_cloudfront_distribution.main.domain_name}"
}

output "s3_frontend_bucket" {
  description = "Name of the S3 bucket for frontend"
  value       = aws_s3_bucket.frontend.id
}

output "s3_memory_bucket" {
  description = "Name of the S3 bucket for memory storage"
  value       = aws_s3_bucket.memory.id
}

output "lambda_function_name" {
  description = "Name of the Lambda function"
  value       = aws_lambda_function.api.function_name
}

output "custom_domain_url" {
  description = "Root URL of the production site"
  value       = var.use_custom_domain ? "https://${var.root_domain}" : ""
}
```

**Explanation:**
- **Purpose:** Exposes important values after `terraform apply`
- **Structure:** `output "name" { description = "..."; value = ... }`
- **Usage:**
  - After apply: Values are printed to console
  - Command line: `terraform output api_gateway_url`
  - Other modules: Can reference outputs from this module
- **Value types:** Can be strings, numbers, lists, maps, or resource attributes
- **Conditional outputs:** Can use ternary operators like variables

**Key concept:** Outputs are the "return values" of your Terraform module - what other systems or people need to know.

---

## Complete Workflow

### 1. Create files in order:
```
1. .gitignore
2. versions.tf
3. variables.tf
4. terraform.tfvars
5. main.tf
6. outputs.tf
```

### 2. Initialize Terraform:
```bash
cd terraform
terraform init
```
- Downloads AWS provider
- Creates `.terraform/` directory
- Creates `.terraform.lock.hcl` (locks provider versions)

### 3. Validate configuration:
```bash
terraform validate
```
- Checks syntax
- Verifies references are valid

### 4. Format code:
```bash
terraform fmt
```
- Auto-formats all `.tf` files

### 5. Plan (preview changes):
```bash
terraform plan
```
- Shows what will be created/modified/destroyed
- **Doesn't make any changes**

### 6. Apply (create infrastructure):
```bash
terraform apply
```
- Prompts for confirmation
- Creates all resources
- Shows outputs at the end

### 7. View outputs:
```bash
terraform output
# or specific output:
terraform output api_gateway_url
```

### 8. Destroy (cleanup):
```bash
terraform destroy
```
- Removes all created resources

---

## File Dependencies Diagram

```
versions.tf (providers)
    ↓
variables.tf (definitions)
    ↓
terraform.tfvars (values) ──┐
    ↓                        │
main.tf (resources) ─────────┼── uses both
    ↓                        │
outputs.tf (expose) ─────────┘
```

---

## Best Practices

1. **Always run `terraform fmt`** before committing
2. **Always run `terraform validate`** before applying
3. **Never commit `.tfstate` files** (already in .gitignore)
4. **Use meaningful resource names** (e.g., `memory`, `frontend`, not `bucket1`, `bucket2`)
5. **Add descriptions** to variables and outputs
6. **Use locals** for repeated values
7. **Tag everything** for cost tracking and organization
8. **Start simple** - add one resource at a time, test, then add more

---

## Common Patterns

### Pattern 1: Naming Convention
```hcl
locals {
  name_prefix = "${var.project_name}-${var.environment}"
}
resource "aws_s3_bucket" "example" {
  bucket = "${local.name_prefix}-example"
}
```

### Pattern 2: Common Tags
```hcl
locals {
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}
resource "aws_s3_bucket" "example" {
  tags = local.common_tags
}
```

### Pattern 3: Conditional Resources
```hcl
resource "aws_resource" "optional" {
  count = var.enable_feature ? 1 : 0
  # ... config ...
}
# Reference: aws_resource.optional[0]
```

### Pattern 4: Data Source Lookup
```hcl
data "aws_vpc" "main" {
  tags = {
    Name = "production"
  }
}
resource "aws_subnet" "example" {
  vpc_id = data.aws_vpc.main.id
}
```

---

## Troubleshooting

**Error: "Provider not found"**
- Run `terraform init`

**Error: "Variable not defined"**
- Check `variables.tf` has the variable
- Check `terraform.tfvars` has the value

**Error: "Resource already exists"**
- Import existing resource: `terraform import aws_s3_bucket.example bucket-name`
- Or destroy and recreate (if safe)

**Error: "Invalid reference"**
- Check resource name matches exactly
- Check attribute name is correct (check AWS provider docs)

---

## Next Steps

1. Start with a simple resource (S3 bucket)
2. Test with `terraform plan`
3. Apply and verify
4. Add more resources incrementally
5. Use `terraform state list` to see what's managed
6. Use `terraform show` to see current state

