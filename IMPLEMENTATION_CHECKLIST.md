# GenAI Assistant - Implementation Checklist

## 🎯 Overview
This checklist guides you through deploying the GenAI Assistant from scratch. Follow each step in order and check off items as you complete them.

**Estimated Time:** 2-4 hours (excluding Bedrock access approval which can take 1-2 days)

---

## Phase 1: AWS Account Setup (30 minutes) (ALREADY DONE)

### 1.1 AWS Account Preparation
- [ ] Have an active AWS account
- [ ] Have AWS CLI installed and configured
- [ ] Have appropriate IAM permissions (AdministratorAccess recommended for initial setup)
- [ ] Select your deployment region (e.g., us-east-1)
- [ ] Note your AWS Account ID: `_________________`

### 1.2 Request Bedrock Model Access (ALREADY DONE)
- [ ] Navigate to Amazon Bedrock console
- [ ] Go to "Model access" in left sidebar
- [ ] Click "Manage model access"
- [ ] Select **Amazon Nova Micro** (amazon.nova-micro-v1:0)
- [ ] Select **Anthropic Claude 3.5 Sonnet** (anthropic.claude-3-5-sonnet-20241022-v2:0)
- [ ] Click "Request model access"
- [ ] Wait for approval (usually instant, but can take up to 24 hours)
- [ ] Verify both models show "Access granted" status

**Screenshot locations for reference:**
- `images/Bedrock1.png` - Model access page
- `images/Bedrock2.png` - Request access
- `images/Bedrock3.png` - Model selection
- `images/Bedrock4.png` - Access granted

---

## Phase 2: S3 Bucket Setup (15 minutes)

### 2.1 Create S3 Bucket
- [ ] Navigate to S3 console
- [ ] Click "Create bucket"
- [ ] Bucket name: `genai-assistant-lambda-code-<your-unique-suffix>`
- [ ] Region: Same as deployment region
- [ ] Block all public access: **Enabled**
- [ ] Versioning: Optional (recommended)
- [ ] Encryption: SSE-S3 (default)
- [ ] Click "Create bucket"
- [ ] Note bucket name: `_________________`

### 2.2 Upload Lambda Files
- [ ] Download `genai-assistant-lambda-function.zip` from `src/assets/`
- [ ] Download `genai-assistant-backend_layer.zip` from `src/assets/`
- [ ] Upload both files to your S3 bucket
- [ ] Verify files are uploaded successfully
- [ ] Note S3 URIs:
  - Lambda function: `s3://<bucket-name>/genai-assistant-lambda-function.zip`
  - Lambda layer: `s3://<bucket-name>/genai-assistant-backend_layer.zip`

---

## Phase 3: GitHub Setup (15 minutes) - ONLY if using Amplify Hosting

### 3.1 Fork Repository
- [ ] Go to https://github.com/fotso94/guidance-for-generative-ai-assistant-on-aws
- [ ] Click "Fork" button
- [ ] Select your GitHub account
- [ ] Wait for fork to complete
- [ ] Note your forked repo URL: `_________________`

### 3.2 Create GitHub Access Token
- [ ] Go to GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens
- [ ] Click "Generate new token"
- [ ] Token name: `amplify-genai-assistant`
- [ ] Expiration: 90 days (or custom)
- [ ] Repository access: Only select repositories → Choose your forked repo
- [ ] Permissions:
  - Contents: Read and write
  - Metadata: Read-only
  - Webhooks: Read and write
- [ ] Click "Generate token"
- [ ] **IMPORTANT:** Copy token immediately (you won't see it again)
- [ ] Store token securely: `_________________`

**Reference:** `images/Amplify_hosting_1.png`, `images/Amplify_hosting_2.png`

---

## Phase 4: CloudFormation Template Preparation (10 minutes)

### 4.1 Download Template
- [ ] Download `guidance-for-genai-assistant.yaml` from `src/assets/`
- [ ] Save to your local machine

### 4.2 Update Template (IMPORTANT!)
- [ ] Open template in text editor
- [ ] Find the Lambda function section (around line 99)
- [ ] Locate the `Code:` section
- [ ] **Replace** the inline `ZipFile:` with S3 reference:

**BEFORE:**
```yaml
Code:
  ZipFile: |
    import json
    ...
```

**AFTER:**
```yaml
Code:
  S3Bucket: YOUR-BUCKET-NAME-HERE
  S3Key: genai-assistant-lambda-function.zip
```

- [ ] Find the Lambda Layer section (search for "AWS::Lambda::LayerVersion")
- [ ] Update with your S3 bucket:
```yaml
Content:
  S3Bucket: YOUR-BUCKET-NAME-HERE
  S3Key: genai-assistant-backend_layer.zip
```

- [ ] Save the updated template
- [ ] Verify bucket name is correct in both places

---

## Phase 5: CloudFormation Deployment (20 minutes)

### 5.1 Deploy via AWS Console

#### Option A: Amplify Hosting
- [ ] Navigate to CloudFormation console
- [ ] Click "Create stack" → "With new resources"
- [ ] Upload your modified template file
- [ ] Click "Next"
- [ ] Stack name: `GenAI-Assistant`
- [ ] Parameters:
  - HostingOption: `Amplify`
  - TokenGithubOauth: `<paste your GitHub token>`
  - RepositoryUrlGithub: `<your forked repo URL>`
- [ ] Click "Next"
- [ ] Configure stack options (leave defaults)
- [ ] Click "Next"
- [ ] Review settings
- [ ] Check "I acknowledge that AWS CloudFormation might create IAM resources with custom names"
- [ ] Click "Submit"

#### Option B: Local Hosting
- [ ] Navigate to CloudFormation console
- [ ] Click "Create stack" → "With new resources"
- [ ] Upload your modified template file
- [ ] Click "Next"
- [ ] Stack name: `GenAI-Assistant`
- [ ] Parameters:
  - HostingOption: `local`
  - TokenGithubOauth: `<leave empty or any value>`
  - RepositoryUrlGithub: `<leave default>`
- [ ] Click "Next"
- [ ] Configure stack options (leave defaults)
- [ ] Click "Next"
- [ ] Review settings
- [ ] Check "I acknowledge that AWS CloudFormation might create IAM resources with custom names"
- [ ] Click "Submit"

### 5.2 Monitor Deployment
- [ ] Watch stack creation progress (takes 5-10 minutes)
- [ ] Check for any errors in "Events" tab
- [ ] Wait for status: **CREATE_COMPLETE**
- [ ] If errors occur, check "Events" tab for details

**Reference:** `images/CFN_Parameters.png`, `images/CFN_output.png`

### 5.3 Capture Outputs
- [ ] Go to "Outputs" tab
- [ ] Note the following values:

| Output Key | Value | Notes |
|------------|-------|-------|
| CognitoUserPoolId | `_________________` | For .env file |
| CognitoUserPoolClientId | `_________________` | For .env file |
| ApiInvokeURL | `_________________` | For .env file |
| DynamoDBTableName | `_________________` | For reference |
| LambdaFunction | `_________________` | For reference |
| AmplifyAppURL | `_________________` | If using Amplify |

---

## Phase 6: Amplify Build (15 minutes) - ONLY if using Amplify Hosting

### 6.1 Trigger Build
- [ ] Navigate to AWS Amplify console
- [ ] Find your app: `GenAI-Assistant-Frontend-GenAI-Assistant`
- [ ] Check if build started automatically
- [ ] If not, click "Run build" on main branch
- [ ] Monitor build progress (takes 5-10 minutes)

**Reference:** `images/AmplifyRunJob1.png`, `images/AmplifyRunJob2.png`

### 6.2 Verify Environment Variables
- [ ] In Amplify console, go to "Environment variables"
- [ ] Verify the following are set:
  - VITE_API_GATEWAY_ENDPOINT
  - VITE_AWS_REGION
  - VITE_USER_POOL_CLIENT_ID
  - VITE_USER_POOL_ID
- [ ] All should be auto-populated from CloudFormation

**Reference:** `images/Amplify_Env_variables.png`

### 6.3 Access Application
- [ ] Wait for build to complete (status: "Deployed")
- [ ] Click on the Amplify app URL from CloudFormation outputs
- [ ] Verify app loads successfully
- [ ] You should see the login/signup page

---

## Phase 7: Local Setup (20 minutes) - ONLY if using Local Hosting

### 7.1 Clone Repository
```bash
git clone https://github.com/fotso94/guidance-for-generative-ai-assistant-on-aws.git
cd guidance-for-generative-ai-assistant-on-aws
```
- [ ] Repository cloned successfully

### 7.2 Create Environment File
- [ ] Create `.env` file in project root
- [ ] Add the following (use values from CloudFormation outputs):

```bash
VITE_IDENTITY_POOL_ID="<leave empty for now>"
VITE_AWS_REGION="us-east-1"
VITE_USER_POOL_ID="<from CloudFormation outputs>"
VITE_USER_POOL_CLIENT_ID="<from CloudFormation outputs>"
VITE_API_GATEWAY_ENDPOINT="<from CloudFormation outputs>"
```

- [ ] Save .env file
- [ ] Verify all values are correct

### 7.3 Install Dependencies
```bash
npm ci
```
- [ ] Dependencies installed successfully (no errors)

### 7.4 Start Development Server
```bash
npm run dev
```
- [ ] Server started successfully
- [ ] Open browser to `http://localhost:8080`
- [ ] Verify app loads

---

## Phase 8: Testing (30 minutes)

### 8.1 User Authentication
- [ ] Click "Create Account" tab
- [ ] Enter username: `test_user_<your_name>`
- [ ] Enter email: `<your_email>`
- [ ] Enter password (min 6 characters)
- [ ] Confirm password
- [ ] Click "Create Account"
- [ ] Check email for verification code
- [ ] Enter verification code
- [ ] Verify account created successfully
- [ ] Login with credentials
- [ ] Verify you see the main chat interface

### 8.2 Basic Chat Functionality
- [ ] Type a simple message: "Hello, what can you do?"
- [ ] Click "Send"
- [ ] Verify loading indicator appears
- [ ] Verify AI response is displayed
- [ ] Verify message appears in chat history
- [ ] Verify timestamp is shown

### 8.3 Model Switching
- [ ] Select "Claude Sonnet 3.5" from dropdown
- [ ] Send message: "What model are you?"
- [ ] Verify response mentions Claude
- [ ] Switch back to "Nova Micro"
- [ ] Send message: "What model are you now?"
- [ ] Verify response mentions Nova

### 8.4 URL Summarization
- [ ] Send message with URL: "Summarize https://aws.amazon.com/bedrock/"
- [ ] Wait for response (may take 10-15 seconds)
- [ ] Verify web content is summarized
- [ ] Check Lambda logs in CloudWatch for URL extraction

### 8.5 YouTube Transcript
- [ ] Send message: "Summarize https://www.youtube.com/watch?v=<any-video-id>"
- [ ] Wait for response
- [ ] Verify transcript is extracted and summarized

### 8.6 PDF Upload
- [ ] Create a small PDF file (< 200KB)
- [ ] Click attachment icon
- [ ] Select PDF file
- [ ] Wait for text extraction
- [ ] Verify file name appears
- [ ] Type: "Summarize this document"
- [ ] Click "Send"
- [ ] Verify PDF content is summarized

### 8.7 Chat History Management
- [ ] Click "Start New Conversation"
- [ ] Send a new message
- [ ] Verify new chat appears in sidebar
- [ ] Click on previous chat in sidebar
- [ ] Verify previous messages load
- [ ] Hover over a chat in sidebar
- [ ] Verify delete button appears
- [ ] Click delete
- [ ] Confirm deletion
- [ ] Verify chat is removed from sidebar

### 8.8 Session Persistence
- [ ] Logout (click "Sign out")
- [ ] Login again
- [ ] Verify chat history is still present
- [ ] Verify you can access previous conversations

---

## Phase 9: Monitoring Setup (20 minutes)

### 9.1 CloudWatch Logs
- [ ] Navigate to CloudWatch console
- [ ] Go to "Log groups"
- [ ] Find `/aws/lambda/GenAI-Assistant-GenAI-Assistant`
- [ ] Verify logs are being created
- [ ] Find `/aws/apigateway/GenAI-API-GenAI-Assistant`
- [ ] Verify API Gateway logs are present

### 9.2 CloudWatch Metrics
- [ ] Go to CloudWatch → Metrics
- [ ] Check Lambda metrics:
  - Invocations
  - Duration
  - Errors
  - Throttles
- [ ] Check API Gateway metrics:
  - Count
  - Latency
  - 4XXError
  - 5XXError

### 9.3 Set Up Alarms (Recommended)
- [ ] Create alarm for Lambda errors > 5 in 5 minutes
- [ ] Create alarm for API Gateway 5XX errors > 10 in 5 minutes
- [ ] Create alarm for Lambda duration > 50 seconds
- [ ] Set up SNS topic for alarm notifications
- [ ] Subscribe your email to SNS topic

### 9.4 Cost Monitoring
- [ ] Navigate to AWS Cost Explorer
- [ ] Create budget for GenAI Assistant
- [ ] Set budget amount: $100/month (adjust as needed)
- [ ] Set up budget alerts at 50%, 80%, 100%
- [ ] Add your email for notifications

---

## Phase 10: Production Hardening (Optional - 1-2 hours)

### 10.1 Security Enhancements
- [ ] Add API Gateway Cognito authorizer
- [ ] Configure API Gateway throttling (e.g., 100 requests/second)
- [ ] Enable AWS WAF for API Gateway (if needed)
- [ ] Review IAM roles for least privilege
- [ ] Enable CloudTrail for audit logging

### 10.2 Performance Optimization
- [ ] Review Lambda memory allocation (increase if needed)
- [ ] Consider Lambda reserved concurrency
- [ ] Enable DynamoDB auto-scaling (if switching from on-demand)
- [ ] Review Bedrock model selection for cost/performance

### 10.3 Backup & Recovery
- [ ] Verify DynamoDB point-in-time recovery is enabled
- [ ] Set up DynamoDB backup schedule
- [ ] Document recovery procedures
- [ ] Test restore from backup

### 10.4 Documentation
- [ ] Document custom configurations
- [ ] Create runbook for common issues
- [ ] Document deployment process
- [ ] Create user guide for end users

---

## Phase 11: Cleanup (If Testing Only)

### 11.1 Delete CloudFormation Stack
- [ ] Navigate to CloudFormation console
- [ ] Select `GenAI-Assistant` stack
- [ ] Click "Delete"
- [ ] Confirm deletion
- [ ] Wait for deletion to complete (5-10 minutes)

### 11.2 Manual Cleanup
- [ ] Delete S3 bucket with Lambda code
- [ ] Delete CloudWatch log groups (if not auto-deleted)
- [ ] Delete any custom CloudWatch alarms
- [ ] Delete SNS topics (if created)
- [ ] Verify no resources remain in AWS console

### 11.3 GitHub Cleanup (if applicable)
- [ ] Revoke GitHub access token
- [ ] Delete forked repository (if no longer needed)

---

## Troubleshooting Checklist

### If CloudFormation Fails
- [ ] Check "Events" tab for error details
- [ ] Verify S3 bucket name is correct in template
- [ ] Verify Lambda files exist in S3
- [ ] Verify IAM permissions are sufficient
- [ ] Check if stack name already exists
- [ ] Verify Bedrock model access is granted

### If Amplify Build Fails
- [ ] Check build logs in Amplify console
- [ ] Verify environment variables are set
- [ ] Verify GitHub token is valid
- [ ] Check repository permissions
- [ ] Verify package.json is valid

### If Login Fails
- [ ] Verify Cognito User Pool exists
- [ ] Check environment variables in .env or Amplify
- [ ] Verify email verification was completed
- [ ] Check browser console for errors
- [ ] Try clearing browser cache

### If Messages Don't Send
- [ ] Check browser console for errors
- [ ] Verify API Gateway endpoint is correct
- [ ] Check Lambda logs in CloudWatch
- [ ] Verify DynamoDB table exists
- [ ] Check Bedrock model access
- [ ] Verify IAM permissions

### If PDF Upload Fails
- [ ] Verify file size < 200KB
- [ ] Verify file type is .pdf
- [ ] Check browser console for errors
- [ ] Try a different PDF file

---

## Success Criteria

You have successfully deployed the GenAI Assistant when:

✅ CloudFormation stack shows CREATE_COMPLETE  
✅ Amplify build shows "Deployed" (if using Amplify)  
✅ You can create a user account and verify email  
✅ You can login successfully  
✅ You can send messages and receive AI responses  
✅ You can upload PDFs and get summaries  
✅ You can send URLs and get summaries  
✅ Chat history persists across sessions  
✅ You can delete chats  
✅ CloudWatch logs show activity  
✅ No errors in CloudWatch logs  

---

## Next Steps After Successful Deployment

1. **Customize the system prompt** in Lambda function for your use case
2. **Add custom features** (e.g., image analysis, audio transcription)
3. **Implement additional security** (API Gateway authorizer, WAF)
4. **Set up CI/CD pipeline** for automated deployments
5. **Create user documentation** for your team
6. **Monitor costs** and optimize as needed
7. **Gather user feedback** and iterate

---

## Support & Resources

- **AWS Documentation:** https://docs.aws.amazon.com/
- **Bedrock Pricing:** https://aws.amazon.com/bedrock/pricing/
- **LangChain Docs:** https://python.langchain.com/
- **GitHub Issues:** https://github.com/fotso94/guidance-for-generative-ai-assistant-on-aws/issues

---

**Deployment Date:** `_________________`  
**Deployed By:** `_________________`  
**AWS Region:** `_________________`  
**Stack Name:** `_________________`  
**Notes:** `_________________`

---

*Good luck with your deployment! 🚀*

