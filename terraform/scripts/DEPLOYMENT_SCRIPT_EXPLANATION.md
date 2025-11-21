# Why Use a Deployment Script Instead of `terraform apply`?

## The Problem: Multi-Step Deployment Dependencies

Your project has **three separate components** that need to be deployed in a specific order:

1. **Lambda Backend** - Needs to be packaged (ZIP) before Terraform can deploy it
2. **Terraform Infrastructure** - Creates AWS resources (S3, Lambda, API Gateway, CloudFront)
3. **Frontend** - Needs to be built with the API URL from Terraform, then deployed to S3

**You can't just run `terraform apply`** because:
- Terraform expects `lambda-deployment.zip` to already exist
- Frontend needs the API Gateway URL from Terraform outputs to build correctly
- Frontend needs the S3 bucket to exist before it can be deployed

---

## The Solution: Orchestration Script

The `deploy.ps1` script orchestrates all these steps in the correct order.

---

## Step-by-Step Breakdown

### **Step 1: Build Lambda Package** (Lines 9-14)

```powershell
Set-Location backend
uv run deploy.py
Set-Location ..
```

**What `deploy.py` does:**
1. Cleans up old packages
2. Uses Docker to install Python dependencies in a Lambda-compatible environment
3. Copies application files (`lambda_handler.py`, `server.py`, etc.)
4. Creates `lambda-deployment.zip` in the `backend/` directory

**Why this is needed:**
- Terraform's `aws_lambda_function` resource expects a ZIP file to exist:
  ```hcl
  resource "aws_lambda_function" "api" {
    filename = "${path.module}/../backend/lambda-deployment.zip"
    source_code_hash = filebase64sha256("${path.module}/../backend/lambda-deployment.zip")
    # ...
  }
  ```
- If the ZIP doesn't exist, `terraform apply` will fail
- The ZIP must contain dependencies compiled for Linux (Lambda's runtime), not Windows

**Why Docker?**
- Your local machine might be Windows/Mac
- Lambda runs on Linux (Amazon Linux)
- Dependencies must be compiled for Linux architecture (`linux/amd64`)
- Docker ensures compatibility by using the official Lambda Python image

---

### **Step 2: Terraform Workspace & Apply** (Lines 16-30)

```powershell
terraform init -input=false

if (-not (terraform workspace list | Select-String $Environment)) {
    terraform workspace new $Environment
} else {
    terraform workspace select $Environment
}

if ($Environment -eq "prod") {
    terraform apply -var-file=prod.tfvars -var="project_name=$ProjectName" -var="environment=$Environment" -auto-approve
} else {
    terraform apply -var="project_name=$ProjectName" -var="environment=$Environment" -auto-approve
}
```

**What this does:**
1. **`terraform init`** - Initializes Terraform (downloads providers, sets up backend)
2. **Workspace management** - Creates/selects environment-specific workspace
   - Workspaces allow separate state files for dev/test/prod
   - Prevents conflicts between environments
3. **Environment-specific apply**:
   - **Production**: Uses `prod.tfvars` file (might have different config)
   - **Other environments**: Uses default `terraform.tfvars`

**Why workspaces?**
- Separate state files: `terraform.tfstate.d/dev/`, `terraform.tfstate.d/prod/`
- Same code, different infrastructure instances
- Prevents accidentally modifying production when working on dev

**Why `-auto-approve`?**
- Script runs non-interactively (no manual confirmation needed)
- Suitable for CI/CD pipelines

---

### **Step 3: Get Terraform Outputs** (Lines 32-34)

```powershell
$ApiUrl        = terraform output -raw api_gateway_url
$FrontendBucket = terraform output -raw s3_frontend_bucket
try { $CustomUrl = terraform output -raw custom_domain_url } catch { $CustomUrl = "" }
```

**What this does:**
- Extracts values from Terraform outputs
- `api_gateway_url` - The API endpoint URL (needed for frontend)
- `s3_frontend_bucket` - The S3 bucket name (where frontend will be deployed)
- `custom_domain_url` - Optional custom domain (if configured)

**Why needed:**
- Frontend needs to know the API URL at **build time** (Next.js environment variable)
- Frontend needs the bucket name to deploy files

---

### **Step 4: Build & Deploy Frontend** (Lines 36-46)

```powershell
Set-Location ..\frontend

# Create production environment file with API URL
"NEXT_PUBLIC_API_URL=$ApiUrl" | Out-File .env.production -Encoding utf8

npm install
npm run build
aws s3 sync .\out "s3://$FrontendBucket/" --delete
```

**What this does:**
1. **Creates `.env.production`** - Sets the API URL for Next.js
   - Next.js reads `NEXT_PUBLIC_*` variables at build time
   - Frontend code will use this URL to call the API
2. **`npm install`** - Installs frontend dependencies
3. **`npm run build`** - Builds the Next.js static site
   - Creates optimized production build in `out/` directory
   - Embeds the API URL into the JavaScript bundle
4. **`aws s3 sync`** - Deploys built files to S3
   - `--delete` flag removes old files (keeps bucket clean)

**Why this order?**
- S3 bucket must exist first (created by Terraform)
- API URL must be known before build (embedded in JavaScript)
- Build must happen before deployment

**Why not in Terraform?**
- Terraform manages **infrastructure**, not **application code**
- Frontend build is a **build step**, not infrastructure
- You could use Terraform's `null_resource` with `local-exec`, but it's messy and not recommended

---

### **Step 5: Summary** (Lines 48-56)

```powershell
$CfUrl = terraform -chdir=terraform output -raw cloudfront_url
Write-Host "Deployment complete!" -ForegroundColor Green
Write-Host "CloudFront URL : $CfUrl" -ForegroundColor Cyan
if ($CustomUrl) {
    Write-Host "Custom domain  : $CustomUrl" -ForegroundColor Cyan
}
Write-Host "API Gateway    : $ApiUrl" -ForegroundColor Cyan
```

**What this does:**
- Displays all important URLs after deployment
- Helps you verify the deployment was successful

---

## Why Not Just `terraform apply`?

### **Problem 1: Lambda ZIP Doesn't Exist**
```bash
# If you run terraform apply directly:
Error: Error creating Lambda function: 
  InvalidParameterValueException: Error unzipping file
```
**Solution:** Script builds the ZIP first

---

### **Problem 2: Frontend Needs API URL at Build Time**
```javascript
// Frontend code needs this:
const API_URL = process.env.NEXT_PUBLIC_API_URL;

// But Terraform hasn't created the API Gateway yet!
```
**Solution:** Script gets the URL from Terraform outputs, then builds frontend

---

### **Problem 3: Frontend Needs S3 Bucket to Exist**
```bash
# If you try to deploy frontend before Terraform:
Error: The specified bucket does not exist
```
**Solution:** Script runs Terraform first, then deploys frontend

---

### **Problem 4: Manual Steps Are Error-Prone**
Without the script, you'd need to:
1. Remember to build Lambda package
2. Run terraform apply
3. Manually copy API URL
4. Create .env.production file
5. Build frontend
6. Deploy to S3
7. Remember to use correct environment

**Solution:** Script automates everything in correct order

---

## Alternative Approaches (And Why They're Not Used)

### **Option 1: Use Terraform `null_resource` with `local-exec`**
```hcl
resource "null_resource" "build_lambda" {
  provisioner "local-exec" {
    command = "cd ../backend && uv run deploy.py"
  }
}

resource "aws_lambda_function" "api" {
  depends_on = [null_resource.build_lambda]
  # ...
}
```

**Problems:**
- Terraform runs provisioners on every apply (even if nothing changed)
- Hard to debug
- Doesn't handle frontend deployment well
- Mixes infrastructure and build steps

---

### **Option 2: Use Terraform for Everything**
```hcl
resource "null_resource" "build_frontend" {
  provisioner "local-exec" {
    command = "cd ../frontend && npm run build && aws s3 sync..."
  }
  depends_on = [aws_s3_bucket.frontend]
}
```

**Problems:**
- Terraform is for infrastructure, not application builds
- Hard to test builds separately
- Slower (runs on every plan/apply)
- Can't easily skip steps

---

### **Option 3: Separate Scripts**
```bash
./build-lambda.sh
terraform apply
./deploy-frontend.sh
```

**Problems:**
- Easy to forget steps
- Hard to ensure correct order
- No single command to deploy everything

---

## Benefits of the Deployment Script

✅ **Single Command**: `.\scripts\deploy.ps1 -Environment dev`

✅ **Correct Order**: Automatically handles dependencies

✅ **Environment Management**: Handles workspaces and configs

✅ **Error Handling**: `$ErrorActionPreference = "Stop"` stops on errors

✅ **Clear Output**: Shows progress and final URLs

✅ **CI/CD Ready**: Non-interactive, can be used in pipelines

✅ **Separation of Concerns**: 
   - Terraform = Infrastructure
   - Script = Orchestration
   - Build tools = Application builds

---

## Typical Workflow

### **Development:**
```powershell
.\terraform\scripts\deploy.ps1 -Environment dev -ProjectName twin
```

### **Production:**
```powershell
.\terraform\scripts\deploy.ps1 -Environment prod -ProjectName twin
```

### **What Happens:**
1. ✅ Lambda package built (with Linux-compatible dependencies)
2. ✅ Terraform creates/updates infrastructure
3. ✅ Frontend built with correct API URL
4. ✅ Frontend deployed to S3
5. ✅ CloudFront serves the frontend
6. ✅ URLs displayed for verification

---

## Key Takeaways

1. **Terraform manages infrastructure** (S3, Lambda, API Gateway, CloudFront)
2. **Build scripts manage application code** (Lambda ZIP, Frontend build)
3. **Deployment script orchestrates everything** in the correct order
4. **Dependencies matter**: Lambda ZIP → Terraform → Frontend Build → Frontend Deploy
5. **Environment separation**: Workspaces keep dev/test/prod isolated

---

## If You Want to Deploy Manually

You can still do it manually, but you must follow the order:

```powershell
# 1. Build Lambda
cd backend
uv run deploy.py
cd ..

# 2. Deploy Infrastructure
cd terraform
terraform init
terraform workspace select dev  # or create it
terraform apply

# 3. Get outputs
$ApiUrl = terraform output -raw api_gateway_url
$Bucket = terraform output -raw s3_frontend_bucket

# 4. Build Frontend
cd ../frontend
"NEXT_PUBLIC_API_URL=$ApiUrl" | Out-File .env.production -Encoding utf8
npm install
npm run build

# 5. Deploy Frontend
aws s3 sync .\out "s3://$Bucket/" --delete
```

**But why do all that when the script does it for you?** 😊

