# 🚀 AWS Amplify Migration Guide

**Quick Reference:** How to switch from Local Development to AWS Amplify Hosting

---

## 📋 Prerequisites

Before migrating to Amplify Hosting, ensure you have:

- ✅ GitHub repository with your code
- ✅ GitHub personal access token (with `repo` permissions)
- ✅ AWS CLI configured
- ✅ CloudFormation stack deployed (GenAI-Assistant-Stack)
- ✅ All code committed and pushed to GitHub

---

## 🎯 Migration Steps

### **Step 1: Create GitHub Personal Access Token (5 minutes)**

#### **Option A: Fine-Grained Token (Recommended)**

1. Go to GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens
2. Click "Generate new token"
3. Configure:
   ```
   Token name: amplify-deployment
   Expiration: 90 days (or custom)
   Repository access: Only select repositories
   Select: fotso94/guidance-for-generative-ai-assistant-on-aws
   
   Permissions:
   ├─ Contents: Read and write
   ├─ Metadata: Read-only (automatically selected)
   └─ Webhooks: Read and write
   ```
4. Click "Generate token"
5. **Copy the token immediately** (you won't see it again!)

#### **Option B: Classic Token**

1. Go to GitHub Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click "Generate new token (classic)"
3. Configure:
   ```
   Note: amplify-deployment
   Expiration: 90 days
   
   Scopes:
   ✅ repo (Full control of private repositories)
   ```
4. Click "Generate token"
5. **Copy the token immediately**

---

### **Step 2: Verify Repository is Up to Date (2 minutes)**

```bash
# Check current status
git status

# Commit any pending changes
git add .
git commit -m "Prepare for Amplify deployment"

# Push to GitHub
git push origin main

# Verify push was successful
git log --oneline -1
```

---

### **Step 3: Update CloudFormation Stack (10 minutes)**

#### **Method A: Using AWS CLI (Recommended)**

```bash
# Set your GitHub token as environment variable
export GITHUB_TOKEN="ghp_your_token_here"

# Update the stack
aws cloudformation update-stack \
  --stack-name GenAI-Assistant-Stack \
  --template-body file://src/assets/guidance-for-genai-assistant.yaml \
  --parameters \
    ParameterKey=HostingOption,ParameterValue=Amplify \
    ParameterKey=TokenGithubOauth,ParameterValue=$GITHUB_TOKEN \
    ParameterKey=RepositoryUrlGithub,ParameterValue=https://github.com/fotso94/guidance-for-generative-ai-assistant-on-aws \
  --capabilities CAPABILITY_NAMED_IAM

# Wait for stack update to complete
aws cloudformation wait stack-update-complete \
  --stack-name GenAI-Assistant-Stack

# Check status
aws cloudformation describe-stacks \
  --stack-name GenAI-Assistant-Stack \
  --query 'Stacks[0].StackStatus' \
  --output text
```

**Expected Output:** `UPDATE_COMPLETE`

#### **Method B: Using Parameter File**

Create a file `amplify-parameters.json`:

```json
[
  {
    "ParameterKey": "HostingOption",
    "ParameterValue": "Amplify"
  },
  {
    "ParameterKey": "TokenGithubOauth",
    "ParameterValue": "ghp_your_token_here"
  },
  {
    "ParameterKey": "RepositoryUrlGithub",
    "ParameterValue": "https://github.com/fotso94/guidance-for-generative-ai-assistant-on-aws"
  }
]
```

Then update the stack:

```bash
aws cloudformation update-stack \
  --stack-name GenAI-Assistant-Stack \
  --template-body file://src/assets/guidance-for-genai-assistant.yaml \
  --parameters file://amplify-parameters.json \
  --capabilities CAPABILITY_NAMED_IAM
```

---

### **Step 4: Monitor Amplify Deployment (5 minutes)**

#### **Get Amplify App ID:**

```bash
aws amplify list-apps --region us-east-1 --query 'apps[0].appId' --output text
```

#### **Get Amplify App URL:**

```bash
aws cloudformation describe-stacks \
  --stack-name GenAI-Assistant-Stack \
  --query 'Stacks[0].Outputs[?OutputKey==`AmplifyAppURL`].OutputValue' \
  --output text
```

**Expected Output:** `https://main.d1234567890abc.amplifyapp.com`

#### **Monitor Build Progress:**

```bash
# Get app ID
APP_ID=$(aws amplify list-apps --region us-east-1 --query 'apps[0].appId' --output text)

# List jobs (builds)
aws amplify list-jobs \
  --app-id $APP_ID \
  --branch-name main \
  --max-results 5 \
  --output table
```

#### **View Build Logs:**

```bash
# Get latest job ID
JOB_ID=$(aws amplify list-jobs \
  --app-id $APP_ID \
  --branch-name main \
  --max-results 1 \
  --query 'jobSummaries[0].jobId' \
  --output text)

# Get job details
aws amplify get-job \
  --app-id $APP_ID \
  --branch-name main \
  --job-id $JOB_ID \
  --output json
```

---

### **Step 5: Verify Deployment (5 minutes)**

#### **1. Access the Application:**

```bash
# Get the URL
AMPLIFY_URL=$(aws cloudformation describe-stacks \
  --stack-name GenAI-Assistant-Stack \
  --query 'Stacks[0].Outputs[?OutputKey==`AmplifyAppURL`].OutputValue' \
  --output text)

echo "Application URL: $AMPLIFY_URL"

# Open in browser (macOS)
open $AMPLIFY_URL
```

#### **2. Test Authentication:**

- Navigate to the Amplify URL
- Sign up with a new account
- Verify email (check your inbox)
- Sign in with credentials
- Confirm you see the chat interface

#### **3. Test Chat Functionality:**

- Send a simple message: "Hello, how are you?"
- Verify response from AI model
- Check that chat history persists
- Test model switching (Nova Pro ↔ Claude Sonnet 4)

#### **4. Verify Backend Integration:**

```bash
# Check Lambda logs
aws logs tail /aws/lambda/GenAI-Assistant-GenAI-Assistant-Stack \
  --since 5m \
  --format short

# Check DynamoDB for new messages
aws dynamodb scan \
  --table-name GenAI-Table-GenAI-Assistant-Stack \
  --max-items 5 \
  --output json
```

---

## 🔍 Troubleshooting

### **Issue 1: Build Fails with "Repository not found"**

**Cause:** GitHub token doesn't have correct permissions

**Solution:**
```bash
# Verify token has repo access
# Regenerate token with correct permissions
# Update CloudFormation stack with new token

aws cloudformation update-stack \
  --stack-name GenAI-Assistant-Stack \
  --use-previous-template \
  --parameters \
    ParameterKey=HostingOption,UsePreviousValue=true \
    ParameterKey=TokenGithubOauth,ParameterValue=NEW_TOKEN \
    ParameterKey=RepositoryUrlGithub,UsePreviousValue=true \
  --capabilities CAPABILITY_NAMED_IAM
```

---

### **Issue 2: Build Fails with "npm install" Error**

**Cause:** Missing dependencies or version conflicts

**Solution:**
```bash
# Test build locally first
npm ci
npm run build

# If successful, push to GitHub
git add .
git commit -m "Fix build dependencies"
git push origin main

# Trigger new Amplify build
APP_ID=$(aws amplify list-apps --query 'apps[0].appId' --output text)
aws amplify start-job \
  --app-id $APP_ID \
  --branch-name main \
  --job-type RELEASE
```

---

### **Issue 3: Environment Variables Not Set**

**Cause:** Amplify doesn't have environment variables configured

**Solution:**
```bash
# The CloudFormation template should auto-configure these
# But you can verify/update manually:

APP_ID=$(aws amplify list-apps --query 'apps[0].appId' --output text)

# Get current environment variables
aws amplify get-app --app-id $APP_ID \
  --query 'app.environmentVariables' \
  --output json

# Update if needed (CloudFormation should handle this)
aws amplify update-app \
  --app-id $APP_ID \
  --environment-variables \
    VITE_AWS_REGION=us-east-1 \
    VITE_USER_POOL_ID=us-east-1_PcdOWkbpi \
    VITE_USER_POOL_CLIENT_ID=6jltih2utsc460jtrf2oha8ta \
    VITE_API_GATEWAY_ENDPOINT=https://0dm3fce1s0.execute-api.us-east-1.amazonaws.com/dev/genai
```

---

### **Issue 4: CORS Errors**

**Cause:** API Gateway CORS not configured for Amplify domain

**Solution:**
```bash
# Get Amplify domain
AMPLIFY_DOMAIN=$(aws amplify list-apps \
  --query 'apps[0].defaultDomain' \
  --output text)

echo "Add this to API Gateway CORS allowed origins:"
echo "https://main.$AMPLIFY_DOMAIN"

# Update API Gateway CORS (if needed)
# This should be handled by CloudFormation, but verify in AWS Console:
# API Gateway → APIs → GenAI-Assistant-API → CORS
```

---

## 🔄 Rollback to Local Development

If you need to switch back to local development:

```bash
aws cloudformation update-stack \
  --stack-name GenAI-Assistant-Stack \
  --use-previous-template \
  --parameters \
    ParameterKey=HostingOption,ParameterValue=local \
    ParameterKey=TokenGithubOauth,UsePreviousValue=true \
    ParameterKey=RepositoryUrlGithub,UsePreviousValue=true \
  --capabilities CAPABILITY_NAMED_IAM

# Wait for update
aws cloudformation wait stack-update-complete \
  --stack-name GenAI-Assistant-Stack

# Verify Amplify resources are deleted
aws amplify list-apps --region us-east-1
```

**Expected Output:** `{"apps": []}`

---

## 📊 Post-Migration Checklist

After successful migration, verify:

- ✅ Amplify app is deployed and accessible
- ✅ Authentication works (sign up, sign in, sign out)
- ✅ Chat functionality works
- ✅ Both AI models work (Nova Pro, Claude Sonnet 4)
- ✅ Chat history persists
- ✅ File upload works (if applicable)
- ✅ Web scraping works (if applicable)
- ✅ YouTube transcript works (after bug fix)
- ✅ HTTPS/SSL is enabled
- ✅ Custom domain configured (if desired)

---

## 🎯 Next Steps After Migration

### **1. Set Up Custom Domain (Optional)**

```bash
APP_ID=$(aws amplify list-apps --query 'apps[0].appId' --output text)

# Add custom domain
aws amplify create-domain-association \
  --app-id $APP_ID \
  --domain-name yourdomain.com \
  --sub-domain-settings \
    prefix=app,branchName=main

# Verify domain
aws amplify get-domain-association \
  --app-id $APP_ID \
  --domain-name yourdomain.com
```

### **2. Set Up Branch Deployments**

```bash
# Create staging branch
git checkout -b staging
git push origin staging

# Add staging branch to Amplify
aws amplify create-branch \
  --app-id $APP_ID \
  --branch-name staging \
  --enable-auto-build

# Access staging at: https://staging.d1234567890abc.amplifyapp.com
```

### **3. Configure Notifications**

```bash
# Add SNS topic for build notifications
aws sns create-topic --name amplify-build-notifications

# Subscribe to notifications
aws sns subscribe \
  --topic-arn arn:aws:sns:us-east-1:123456789012:amplify-build-notifications \
  --protocol email \
  --notification-endpoint your-email@example.com
```

### **4. Set Up Monitoring**

```bash
# Enable CloudWatch alarms for Amplify
aws cloudwatch put-metric-alarm \
  --alarm-name amplify-build-failures \
  --alarm-description "Alert on Amplify build failures" \
  --metric-name BuildFailures \
  --namespace AWS/Amplify \
  --statistic Sum \
  --period 300 \
  --threshold 1 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1
```

---

## 💰 Cost Monitoring

After migration, monitor Amplify costs:

```bash
# Get Amplify costs for current month
aws ce get-cost-and-usage \
  --time-period Start=$(date -u +%Y-%m-01),End=$(date -u +%Y-%m-%d) \
  --granularity MONTHLY \
  --metrics BlendedCost \
  --filter file://amplify-cost-filter.json
```

**amplify-cost-filter.json:**
```json
{
  "Dimensions": {
    "Key": "SERVICE",
    "Values": ["AWS Amplify"]
  }
}
```

---

## 📚 Useful Commands

### **Amplify Management:**

```bash
# List all Amplify apps
aws amplify list-apps --region us-east-1

# Get app details
aws amplify get-app --app-id $APP_ID

# List branches
aws amplify list-branches --app-id $APP_ID

# Trigger manual build
aws amplify start-job --app-id $APP_ID --branch-name main --job-type RELEASE

# Stop a running build
aws amplify stop-job --app-id $APP_ID --branch-name main --job-id $JOB_ID

# Delete Amplify app (careful!)
aws amplify delete-app --app-id $APP_ID
```

### **Monitoring:**

```bash
# View recent builds
aws amplify list-jobs --app-id $APP_ID --branch-name main --max-results 10

# Get build logs
aws amplify get-job --app-id $APP_ID --branch-name main --job-id $JOB_ID

# View CloudWatch logs
aws logs tail /aws/amplify/$APP_ID --follow
```

---

## 🎉 Success Criteria

Your migration is successful when:

1. ✅ Amplify app is accessible via HTTPS URL
2. ✅ All features work identically to local development
3. ✅ Auto-deploy works (push to GitHub → auto-build)
4. ✅ Performance is good (< 3 seconds page load)
5. ✅ No CORS errors
6. ✅ Authentication works correctly
7. ✅ Chat history persists
8. ✅ Cost is within expected range (~$1.62/month)

---

## 📞 Support

If you encounter issues:

1. Check CloudFormation stack events
2. Check Amplify build logs
3. Check Lambda function logs
4. Verify GitHub token permissions
5. Verify environment variables
6. Test locally first (`npm run build`)

---

**Migration Guide Version:** 1.0  
**Last Updated:** October 1, 2025  
**Estimated Migration Time:** 25 minutes

