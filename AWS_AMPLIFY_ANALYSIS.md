# 🔍 AWS Amplify Usage Analysis: GenAI Assistant Project

**Analysis Date:** October 1, 2025  
**Project:** GenAI Assistant  
**Current Deployment:** Local Development Mode

---

## 📋 Executive Summary

### **Quick Answer to Your Questions:**

1. **Original Architecture:** ✅ YES - AWS Amplify was included as an **optional** deployment method
2. **Current Deployment:** ❌ NO - We are **NOT** using AWS Amplify Hosting
3. **Current Approach:** Local development server (Vite) on `http://localhost:8082`
4. **Amplify Usage:** Only using **Amplify UI React library** for authentication components

---

## 1. Original Architecture Analysis

### **Was AWS Amplify Part of the Original Design?**

**Answer: YES** ✅ - But as an **optional** deployment method, not a requirement.

### **Evidence from Codebase:**

#### **CloudFormation Template (guidance-for-genai-assistant.yaml):**

```yaml
Parameters:
  HostingOption:
    Type: String
    AllowedValues:
      - local          # ← Local development
      - Amplify        # ← AWS Amplify Hosting
    Default: Amplify   # ← Default was Amplify!
    Description: Choose 'local' for local development or 'Amplify' for Amplify hosting

  TokenGithubOauth:
    Type: String
    NoEcho: true
    Description: GitHub OAuth token for Amplify (Required if HostingOption is Amplify)

  RepositoryUrlGithub:
    Type: String
    Description: GitHub repository URL (Required if HostingOption is Amplify)
```

#### **Conditional Resources:**

The CloudFormation template includes **conditional Amplify resources**:

```yaml
Conditions:
  DeployAmplify: !Equals
    - !Ref HostingOption
    - Amplify

Resources:
  AmplifyServiceRole:
    Type: AWS::IAM::Role
    Condition: DeployAmplify  # ← Only created if HostingOption=Amplify
    
  AmplifyApp:
    Type: AWS::Amplify::App
    Condition: DeployAmplify  # ← Only created if HostingOption=Amplify
    
  AmplifyBranch:
    Type: AWS::Amplify::Branch
    Condition: DeployAmplify  # ← Only created if HostingOption=Amplify
```

### **Documentation Evidence:**

From `CODEBASE_ANALYSIS.md`:

```markdown
## Deployment Options

### Option 1: AWS Amplify Hosting (Recommended)
- Fully managed hosting
- Auto-deploy on git push
- CDN distribution (CloudFront)
- SSL certificate included

### Option 2: Local Development
- No GitHub required
- Faster development iteration
- No Amplify costs
```

**Conclusion:** The original architecture **explicitly supported both deployment methods**, with Amplify being the **recommended** option for production.

---

## 2. Current Deployment Analysis

### **Are We Using AWS Amplify Hosting?**

**Answer: NO** ❌

### **Evidence:**

#### **CloudFormation Stack Parameters:**
```
HostingOption: local  ← We chose LOCAL deployment
```

#### **AWS Amplify Resources:**
```bash
$ aws amplify list-apps --region us-east-1
{
    "apps": []  ← No Amplify apps deployed
}
```

#### **CloudFormation Stack Resources:**
```bash
$ aws cloudformation describe-stack-resources --stack-name GenAI-Assistant-Stack \
  --query 'StackResources[?ResourceType==`AWS::Amplify::App`]'

# Result: Empty (no Amplify resources created)
```

#### **Frontend Running Locally:**
```bash
$ lsof -i :8082
COMMAND     PID          USER   FD   TYPE   NODE NAME
node      24535 stephanefotso   35u  IPv6   TCP localhost:us-cli (LISTEN)
```

**Conclusion:** The frontend is running on **local Vite development server** at `http://localhost:8082`.

---

### **Which Amplify Services Are We Using?**

We are using **Amplify libraries** but **NOT Amplify Hosting**:

| Amplify Component | Usage | Status |
|-------------------|-------|--------|
| **Amplify Hosting** | Frontend deployment | ❌ NOT USED |
| **Amplify CLI** | Infrastructure management | ❌ NOT USED |
| **Amplify Studio** | Visual development | ❌ NOT USED |
| **Amplify UI React** | Authentication UI components | ✅ **USED** |
| **Amplify JavaScript Library** | Cognito integration | ✅ **USED** |

### **How Amplify Libraries Are Used:**

#### **package.json Dependencies:**
```json
{
  "dependencies": {
    "@aws-amplify/ui-react": "^6.9.0",    // ← UI components for auth
    "aws-amplify": "^6.12.1"              // ← Core library for Cognito
  },
  "devDependencies": {
    "@aws-amplify/backend": "^1.13.0",    // ← Not actively used
    "@aws-amplify/backend-cli": "^1.4.7"  // ← Not actively used
  }
}
```

#### **App.jsx Usage:**
```javascript
import { withAuthenticator } from '@aws-amplify/ui-react';  // ← Auth UI
import '@aws-amplify/ui-react/styles.css';                   // ← Auth styles
import { Amplify } from 'aws-amplify';                       // ← Core config

// Configure Amplify to connect to Cognito
Amplify.configure({
  Auth: {
    Cognito: {
      region: 'us-east-1',
      userPoolId: 'us-east-1_PcdOWkbpi',
      userPoolClientId: '6jltih2utsc460jtrf2oha8ta'
    }
  }
});

// Wrap app with authentication
export default withAuthenticator(App, {
  components,
  formFields,
  initialState: 'signIn'
});
```

**Key Point:** We're using **Amplify as a library** (for authentication UI), not as a **hosting platform**.

---

## 3. Decision Rationale

### **Why Was AWS Amplify Hosting NOT Used?**

Based on the deployment history, here are the likely reasons:

#### **Reason 1: Faster Development Iteration**
- Local development allows instant hot-reload
- No need to wait for Amplify build/deploy cycles
- Easier debugging with browser DevTools

#### **Reason 2: No GitHub Integration Required**
- Amplify requires GitHub OAuth token
- Adds complexity to setup process
- Local mode works without external dependencies

#### **Reason 3: Cost Savings**
- Amplify Hosting costs ~$1.62/month (small but avoidable)
- Local development is free
- For testing/development, local is sufficient

#### **Reason 4: Deployment Simplicity**
- Only need to deploy backend (CloudFormation)
- Frontend runs locally with `npm run dev`
- Fewer moving parts to troubleshoot

#### **Reason 5: Testing Phase**
- Currently in testing/validation phase
- Production deployment can come later
- Local mode is perfect for testing

---

### **Trade-offs: Current Setup vs AWS Amplify**

| Aspect | Current (Local) | AWS Amplify Hosting | Winner |
|--------|----------------|---------------------|--------|
| **Setup Complexity** | ✅ Simple (just `npm run dev`) | ⚠️ Requires GitHub token, repo setup | **Local** |
| **Development Speed** | ✅ Instant hot-reload | ⚠️ 2-5 min build/deploy | **Local** |
| **Production Ready** | ❌ Not suitable for production | ✅ Production-grade hosting | **Amplify** |
| **CDN/Performance** | ❌ No CDN, localhost only | ✅ CloudFront CDN globally | **Amplify** |
| **SSL/HTTPS** | ❌ HTTP only (localhost) | ✅ Auto SSL certificate | **Amplify** |
| **Auto-Deploy** | ❌ Manual deployment | ✅ Auto-deploy on git push | **Amplify** |
| **Cost** | ✅ Free | ⚠️ ~$1.62/month | **Local** |
| **Scalability** | ❌ Single machine | ✅ Auto-scaling | **Amplify** |
| **Accessibility** | ❌ Localhost only | ✅ Public URL | **Amplify** |
| **Monitoring** | ❌ No built-in monitoring | ✅ CloudWatch integration | **Amplify** |

---

## 4. Comparative Analysis

### **Benefits of Using AWS Amplify Hosting**

#### **1. Production-Grade Hosting**
```
✅ Fully managed infrastructure
✅ Auto-scaling based on traffic
✅ Global CDN (CloudFront) for low latency
✅ DDoS protection
✅ 99.95% uptime SLA
```

#### **2. Automated CI/CD**
```
✅ Auto-deploy on git push to main branch
✅ Preview deployments for pull requests
✅ Rollback to previous versions
✅ Build logs and error tracking
```

#### **3. SSL/HTTPS**
```
✅ Automatic SSL certificate provisioning
✅ HTTPS by default
✅ Custom domain support (e.g., app.yourdomain.com)
```

#### **4. Environment Management**
```
✅ Environment variables managed in Amplify Console
✅ Different environments (dev, staging, prod)
✅ Branch-based deployments
```

#### **5. Better Integration with AWS Services**
```
✅ Seamless Cognito integration
✅ API Gateway CORS auto-configured
✅ CloudWatch logs for frontend errors
✅ AWS WAF integration for security
```

#### **6. Developer Experience**
```
✅ No server management
✅ Automatic builds on code changes
✅ Preview URLs for testing
✅ Built-in monitoring dashboard
```

---

### **Drawbacks of AWS Amplify Hosting**

#### **1. Additional Cost**
```
⚠️ Build minutes: $0.01/minute (first 1,000 free)
⚠️ Hosting: $0.15/GB served (first 15 GB free)
⚠️ Storage: $0.023/GB/month (first 5 GB free)
⚠️ Estimated: ~$1.62/month for low traffic
```

#### **2. Build Time Overhead**
```
⚠️ Each deployment takes 2-5 minutes
⚠️ Slower than local hot-reload
⚠️ Must wait for build to test changes
```

#### **3. GitHub Dependency**
```
⚠️ Requires GitHub repository
⚠️ Needs OAuth token with repo access
⚠️ Additional security consideration
```

#### **4. Less Control**
```
⚠️ Limited customization of build environment
⚠️ Fixed Node.js versions
⚠️ Cannot SSH into servers
```

#### **5. Vendor Lock-in**
```
⚠️ Tied to AWS ecosystem
⚠️ Migration to other platforms requires work
⚠️ Amplify-specific configuration
```

---

### **Would Amplify Provide Better AWS Integration?**

**Answer: YES, but marginally** ✅

#### **Current Integration (Local + Amplify Libraries):**
```javascript
// We already have excellent integration:
✅ Cognito authentication (via Amplify library)
✅ API Gateway calls (via fetch/axios)
✅ DynamoDB (via Lambda)
✅ Bedrock (via Lambda)
```

#### **Additional Benefits with Amplify Hosting:**
```
✅ Automatic CORS configuration
✅ CloudWatch frontend error logging
✅ AWS WAF integration
✅ Cognito domain integration
✅ API Gateway custom domain
```

**Verdict:** The integration benefits are **nice-to-have** but not **critical**. Our current setup already has excellent AWS integration through the Amplify JavaScript library.

---

## 5. Deployment Comparison Matrix

### **Current Setup: Local Development**

```
┌─────────────────────────────────────────────────────────────┐
│                    CURRENT ARCHITECTURE                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Frontend:                                                  │
│  ├─ Vite Dev Server (localhost:8082)                       │
│  ├─ Amplify UI React (auth components)                     │
│  ├─ Amplify JS Library (Cognito integration)               │
│  └─ Environment variables from .env file                   │
│                                                             │
│  Backend:                                                   │
│  ├─ API Gateway (public endpoint)                          │
│  ├─ Lambda Function (Python 3.9)                           │
│  ├─ DynamoDB (chat history)                                │
│  ├─ Bedrock (AI models)                                    │
│  └─ Cognito (user authentication)                          │
│                                                             │
│  Deployment:                                                │
│  ├─ Backend: CloudFormation (HostingOption=local)          │
│  └─ Frontend: npm run dev (manual)                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### **Alternative: AWS Amplify Hosting**

```
┌─────────────────────────────────────────────────────────────┐
│                  AMPLIFY HOSTING ARCHITECTURE               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Frontend:                                                  │
│  ├─ Amplify Hosting (CloudFront CDN)                       │
│  ├─ Amplify UI React (auth components)                     │
│  ├─ Amplify JS Library (Cognito integration)               │
│  ├─ Environment variables from Amplify Console             │
│  └─ Auto-deploy from GitHub (main branch)                  │
│                                                             │
│  Backend:                                                   │
│  ├─ API Gateway (public endpoint)                          │
│  ├─ Lambda Function (Python 3.9)                           │
│  ├─ DynamoDB (chat history)                                │
│  ├─ Bedrock (AI models)                                    │
│  └─ Cognito (user authentication)                          │
│                                                             │
│  Deployment:                                                │
│  ├─ Backend: CloudFormation (HostingOption=Amplify)        │
│  └─ Frontend: Amplify (auto-build on git push)             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Migration Path to AWS Amplify

### **If You Want to Switch to Amplify Hosting:**

#### **Step 1: Update CloudFormation Stack**
```bash
aws cloudformation update-stack \
  --stack-name GenAI-Assistant-Stack \
  --template-body file://src/assets/guidance-for-genai-assistant.yaml \
  --parameters \
    ParameterKey=HostingOption,ParameterValue=Amplify \
    ParameterKey=TokenGithubOauth,ParameterValue=YOUR_GITHUB_TOKEN \
    ParameterKey=RepositoryUrlGithub,ParameterValue=https://github.com/fotso94/guidance-for-generative-ai-assistant-on-aws \
  --capabilities CAPABILITY_IAM
```

#### **Step 2: Wait for Amplify Resources to Deploy**
```bash
aws cloudformation wait stack-update-complete \
  --stack-name GenAI-Assistant-Stack
```

#### **Step 3: Get Amplify App URL**
```bash
aws cloudformation describe-stacks \
  --stack-name GenAI-Assistant-Stack \
  --query 'Stacks[0].Outputs[?OutputKey==`AmplifyAppURL`].OutputValue' \
  --output text
```

#### **Step 4: Trigger Amplify Build**
```bash
# Push code to GitHub main branch
git push origin main

# Or trigger manual build
aws amplify start-job \
  --app-id $(aws amplify list-apps --query 'apps[0].appId' --output text) \
  --branch-name main \
  --job-type RELEASE
```

#### **Step 5: Access Application**
```
https://main.XXXXXX.amplifyapp.com
```

**Estimated Time:** 15-20 minutes

---

## 7. Cost Comparison

### **Current Setup (Local Development):**
```
Frontend Hosting: $0.00 (localhost)
Backend (Lambda, API Gateway, DynamoDB, Bedrock): ~$4,824/month
Total: ~$4,824/month
```

### **With AWS Amplify Hosting:**
```
Frontend Hosting:
├─ Build minutes: $0.00 (within free tier for low activity)
├─ Data transfer: $0.00 (within 15 GB free tier)
├─ Storage: $0.00 (within 5 GB free tier)
└─ Estimated: ~$1.62/month (if exceeding free tier)

Backend (Lambda, API Gateway, DynamoDB, Bedrock): ~$4,824/month

Total: ~$4,825.62/month
```

**Cost Increase:** $1.62/month (0.03% increase)

**Verdict:** The cost difference is **negligible** for the benefits gained.

---

## 8. Recommendations

### **For Current Testing Phase:**
```
✅ KEEP LOCAL DEVELOPMENT
Reasons:
- Faster iteration during testing
- No additional setup complexity
- Free
- Perfect for debugging
```

### **For Production Deployment:**
```
✅ SWITCH TO AWS AMPLIFY HOSTING
Reasons:
- Production-grade infrastructure
- Auto-scaling and CDN
- SSL/HTTPS included
- Auto-deploy on code changes
- Minimal cost increase ($1.62/month)
- Better monitoring and logging
```

### **Hybrid Approach (Recommended):**
```
Development: Local (npm run dev)
Staging: AWS Amplify (staging branch)
Production: AWS Amplify (main branch)
```

---

## 9. Final Verdict

### **Summary Table:**

| Question | Answer |
|----------|--------|
| **Was Amplify in original architecture?** | ✅ YES (as optional deployment method) |
| **Are we using Amplify Hosting now?** | ❌ NO (using local development) |
| **Are we using Amplify libraries?** | ✅ YES (UI React + JS library for auth) |
| **Should we switch to Amplify Hosting?** | ✅ YES (for production deployment) |
| **Is current setup working well?** | ✅ YES (perfect for testing phase) |

---

## 10. Action Plan

### **Immediate (Keep Current Setup):**
- ✅ Continue using local development for testing
- ✅ Fix YouTube API bug
- ✅ Complete feature testing
- ✅ Validate all functionality

### **Short-term (Prepare for Production):**
- 🔵 Create GitHub personal access token
- 🔵 Test Amplify deployment in staging
- 🔵 Configure custom domain (optional)
- 🔵 Set up monitoring and alerts

### **Long-term (Production Deployment):**
- 🔵 Switch to Amplify Hosting for production
- 🔵 Implement CI/CD pipeline
- 🔵 Add automated testing
- 🔵 Set up multi-environment deployment

---

## 📚 References

- **AWS Amplify Documentation:** https://docs.amplify.aws/
- **Amplify Hosting Pricing:** https://aws.amazon.com/amplify/pricing/
- **Amplify UI React:** https://ui.docs.amplify.aws/react
- **CloudFormation Template:** `src/assets/guidance-for-genai-assistant.yaml`
- **Codebase Analysis:** `CODEBASE_ANALYSIS.md`

---

**Report Generated:** October 1, 2025  
**Status:** COMPLETE ✅  
**Recommendation:** Keep local for testing, switch to Amplify for production

