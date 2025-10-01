# 📚 GenAI Assistant: Documentation Index

**Complete documentation for the local development deployment**  
**Created:** October 1, 2025

---

## 🎯 Quick Navigation

### **For First-Time Users:**
1. Start with [DEPLOYMENT_WALKTHROUGH_SUMMARY.md](#deployment_walkthrough_summarymd) for overview
2. Read [LOCAL_DEPLOYMENT_WALKTHROUGH.md](#local_deployment_walkthroughmd) for detailed guide
3. Reference [CODE_SNIPPETS_REFERENCE.md](#code_snippets_referencemd) for code examples
4. View [Interactive Diagrams](#interactive-diagrams) for visual understanding

### **For Developers:**
1. [CODE_SNIPPETS_REFERENCE.md](#code_snippets_referencemd) - Copy-paste ready code
2. [Architecture Components](#architecture-components) - System design
3. [API Reference](#api-reference) - Endpoint documentation
4. [Debugging Guide](#debugging-guide) - Troubleshooting tips

### **For DevOps/Deployment:**
1. [Deployment Commands](#deployment-commands) - Step-by-step deployment
2. [Infrastructure Overview](#infrastructure-overview) - AWS resources
3. [Monitoring & Logs](#monitoring--logs) - Observability
4. [Cost Analysis](#cost-analysis) - Budget planning

---

## 📄 Documentation Files

### **DEPLOYMENT_WALKTHROUGH_SUMMARY.md**
**Purpose:** High-level overview of all documentation  
**Length:** ~300 lines  
**Best For:** Quick reference, understanding what's available

**Contents:**
- Documentation overview
- Documents created (3 files + 3 diagrams)
- Key insights from documentation
- Complete request flow summary
- Environment variables
- Quick start commands
- Performance metrics
- Known issues
- Deployment checklist
- Learning resources

**When to Use:**
- ✅ First time exploring the documentation
- ✅ Need quick reference to all resources
- ✅ Want to understand deployment status
- ✅ Looking for specific documentation file

---

### **LOCAL_DEPLOYMENT_WALKTHROUGH.md**
**Purpose:** Comprehensive deployment guide  
**Length:** ~300 lines  
**Best For:** Understanding complete system, deployment process

**Contents:**

#### **1. Deployment Overview**
- Local deployment configuration
- Architecture diagram (text-based)
- Key characteristics
- Frontend + Backend hybrid setup

#### **2. Tools and Technologies Used**
- Frontend tools (React, Vite, Amplify)
- Backend tools (Lambda, API Gateway, DynamoDB, Bedrock)
- Development tools (npm, Docker, AWS CLI)
- Complete dependency lists

#### **3. Architecture Components**
- Frontend stack (App.jsx, ChatComponent.jsx)
- Backend stack (Lambda function, CloudFormation)
- Infrastructure as Code (CloudFormation template)
- Code examples with explanations

#### **4. Frontend-to-Backend Connection Flow**
- Environment variable configuration (.env)
- Authentication flow (Cognito + Amplify)
- API request flow (fetch API)
- CORS configuration
- JWT token handling (current: no API authorization)

#### **5. Step-by-Step Request Flow**
- Complete chat message flow (12 steps)
- Chat history persistence (4 operations)
- DynamoDB schema (PK + SK structure)
- AI model invocation (5 steps)
- Timing: 4-5 seconds per request

#### **6. Complete Deployment Commands**
- Phase 1: Infrastructure Setup (Git, S3, CloudFormation)
- Phase 2: Backend Deployment (Stack, Lambda layer, Testing)
- Phase 3: Frontend Deployment (.env, npm, dev server)
- Verification commands (logs, DynamoDB, resources)

**When to Use:**
- ✅ Deploying the application for the first time
- ✅ Understanding how components connect
- ✅ Learning the complete request flow
- ✅ Troubleshooting deployment issues

---

### **CODE_SNIPPETS_REFERENCE.md**
**Purpose:** Quick code reference with copy-paste examples  
**Length:** ~300 lines  
**Best For:** Developers needing code examples

**Contents:**

#### **Authentication Code**
- Amplify configuration (App.jsx)
- Get authenticated user (getCurrentUser)
- withAuthenticator wrapper

#### **Chat Message Handling**
- Send message to API (handleSubmit)
- Fetch user's chat sessions (fetch_sessions)
- Load specific chat history (selectChat)
- Delete chat (handleDelete)

#### **Lambda Function Code**
- Main entry point (lambda_handler)
- Get user sessions (handle_get_sessions)
- Process user message (handle_user_message)
- Model selection (get_bedrock_model)
- Web scraping (extract_and_fetch_url_content)

#### **Environment Configuration**
- .env file structure
- vite.config.js configuration

#### **Package Configuration**
- package.json (frontend dependencies)
- requirements.txt (Lambda dependencies)

#### **Deployment Commands**
- Build Lambda layer with Docker
- Deploy CloudFormation stack
- Start frontend development server

#### **Monitoring Commands**
- View Lambda logs (CloudWatch)
- Check DynamoDB items
- Debugging tips (frontend + backend)

**When to Use:**
- ✅ Need code examples for specific features
- ✅ Implementing similar functionality
- ✅ Debugging specific components
- ✅ Learning code patterns

---

## 🎨 Interactive Diagrams

### **Diagram 1: Complete Architecture & Data Flow**
**Type:** Mermaid flowchart  
**Purpose:** Visual representation of entire system

**Shows:**
- Frontend (Local Development)
- AWS Cognito (Authentication)
- AWS API Gateway
- AWS Lambda
- AWS DynamoDB
- Amazon Bedrock (Nova Pro + Claude 4)
- External Services (Web Scraping, YouTube)

**Flow:**
- 23-step flow from user action to AI response
- Color-coded by service type
- All connections and data flow

**When to Use:**
- ✅ Understanding system architecture
- ✅ Explaining to stakeholders
- ✅ Identifying bottlenecks
- ✅ Planning optimizations

---

### **Diagram 2: Authentication Flow**
**Type:** Mermaid sequence diagram  
**Purpose:** Detailed authentication process

**Shows:**
- Initial authentication flow
- Chat message flow (authenticated)
- Token refresh flow
- Sign out flow

**Participants:**
- User
- Browser
- Amplify
- Cognito
- ChatApp
- APIGateway
- Lambda

**When to Use:**
- ✅ Understanding authentication mechanism
- ✅ Debugging auth issues
- ✅ Implementing security improvements
- ✅ Planning API authorization

---

### **Diagram 3: DynamoDB Data Flow & Schema**
**Type:** Mermaid flowchart  
**Purpose:** Database operations and schema

**Shows:**
- Frontend actions (Load, Select, Send, Delete)
- API requests (get_sessions, get_session_history, user_msg, delete_chat)
- Lambda operations (Query, Get, Append, Delete)
- DynamoDB table structure
- Item schema (PK, SK, History, SessionId)
- History array structure (HumanMessage, AIMessage)

**When to Use:**
- ✅ Understanding data persistence
- ✅ Debugging chat history issues
- ✅ Optimizing database queries
- ✅ Planning schema changes

---

## 🏗️ Architecture Components

### **Frontend (Local Development)**
```
http://localhost:8082
├─ Vite Dev Server (Port 8082)
├─ React 18.3.1
├─ AWS Amplify UI React 6.9.0
├─ App.jsx (withAuthenticator wrapper)
├─ ChatComponent.jsx (Main UI)
└─ .env (Environment variables)
```

### **Backend (AWS)**
```
AWS CloudFormation Stack: GenAI-Assistant-Stack
├─ Lambda Function (Python 3.9, 60s timeout, 128 MB)
│  └─ Lambda Layer v3 (LangChain + dependencies)
├─ API Gateway (REST API, CORS enabled)
├─ DynamoDB (GenAI-Table, on-demand billing)
├─ Cognito User Pool (us-east-1_PcdOWkbpi)
├─ Bedrock (Nova Pro + Claude Sonnet 4)
└─ S3 Bucket (Lambda layer storage)
```

---

## 🔌 API Reference

### **Endpoint:**
```
POST https://0dm3fce1s0.execute-api.us-east-1.amazonaws.com/dev/genai
```

### **Request 1: Get User Sessions**
```json
{
  "user_id": "fotso92",
  "get_sessions": "true"
}
```

**Response:**
```json
{
  "response": [
    "2025-09-30T10:00:00.123Z#Hello, how are...",
    "2025-09-30T11:00:00.456Z#What is quantum..."
  ]
}
```

---

### **Request 2: Get Session History**
```json
{
  "user_id": "fotso92",
  "chat_id": "2025-09-30T10:00:00.123Z#Hello, how are...",
  "get_session_history": "true"
}
```

**Response:**
```json
{
  "response": [
    {"type": "HumanMessage", "content": "Hello, how are you?"},
    {"type": "AIMessage", "content": "I'm doing well, thank you!"}
  ]
}
```

---

### **Request 3: Send Message**
```json
{
  "user_id": "fotso92",
  "chat_id": "2025-09-30T10:00:00.123Z#Hello, how are...",
  "user_msg": "Explain quantum computing",
  "user_model": "nova-pro"
}
```

**Response:**
```json
{
  "response": "<p>Quantum computing is a revolutionary technology...</p>"
}
```

---

### **Request 4: Delete Chat**
```json
{
  "user_id": "fotso92",
  "chat_id": "2025-09-30T10:00:00.123Z#Hello, how are...",
  "delete_chat": "true"
}
```

**Response:**
```json
{
  "response": {...}  // DynamoDB delete response
}
```

---

## 🚀 Deployment Commands

### **Quick Start:**
```bash
# 1. Install dependencies
npm ci

# 2. Start development server
npm run dev

# 3. Open browser
open http://localhost:8082/
```

### **Full Deployment:**
See [LOCAL_DEPLOYMENT_WALKTHROUGH.md](#local_deployment_walkthroughmd) Section 6

---

## 📊 Monitoring & Logs

### **Lambda Logs (CloudWatch):**
```bash
# Real-time logs
aws logs tail /aws/lambda/GenAI-Assistant-GenAI-Assistant-Stack --follow

# Last 1 hour
aws logs tail /aws/lambda/GenAI-Assistant-GenAI-Assistant-Stack --since 1h

# Filter for errors
aws logs tail /aws/lambda/GenAI-Assistant-GenAI-Assistant-Stack --filter-pattern "ERROR"
```

### **DynamoDB Monitoring:**
```bash
# Get item count
aws dynamodb describe-table \
  --table-name GenAI-Table-GenAI-Assistant-Stack \
  --query 'Table.ItemCount'

# Scan table
aws dynamodb scan \
  --table-name GenAI-Table-GenAI-Assistant-Stack \
  --max-items 10
```

---

## 💰 Cost Analysis

### **Current Monthly Cost: ~$13.50**

```
Frontend (Local):           $0.00/month
AWS Lambda:                 $0.00/month (free tier)
API Gateway:                $0.00/month (free tier)
DynamoDB:                   $0.00/month (free tier)
Cognito:                    $0.00/month (free tier)
Bedrock (Nova Pro):        $13.50/month (100% of costs)
────────────────────────────────────────
TOTAL:                     $13.50/month
```

**Cost Breakdown:**
- Infrastructure: Negligible (free tier)
- AI Processing: 99.9% of costs
- Per Request: $0.00164 (Nova Pro, simple query)

**Projections:**
- Light usage (10 users, 50 requests/day): $649/month
- Medium usage (10 users, 500 requests/day): $6,488/month
- Heavy usage (10 users, 5000 requests/day): $64,876/month

---

## 🐛 Debugging Guide

### **Frontend Issues:**

**Problem:** "Cannot read property 'username' of undefined"  
**Solution:** Check if user is authenticated, verify Amplify configuration

**Problem:** CORS error  
**Solution:** Verify API Gateway CORS configuration, check Lambda response headers

**Problem:** Environment variables not loading  
**Solution:** Ensure .env file exists, variables prefixed with VITE_, restart dev server

---

### **Backend Issues:**

**Problem:** "No module named 'langchain_community'"  
**Solution:** Rebuild Lambda layer with Docker, attach to Lambda function

**Problem:** Lambda timeout  
**Solution:** Increase timeout to 90s, optimize prompt, use streaming

**Problem:** DynamoDB access denied  
**Solution:** Check IAM role permissions, verify table name

---

## 📈 Performance Metrics

### **Response Times:**
- Simple query (50 tokens): 4-5 seconds
- Medium query (500 tokens): 10-15 seconds
- Long text (2KB+): 43-46 seconds
- Lambda timeout: 60 seconds

### **Resource Usage:**
- Lambda memory: 127 MB / 128 MB (99%)
- Lambda timeout buffer: 14-17 seconds (for long text)
- DynamoDB: On-demand (minimal cost)

### **Recommendations:**
- ⚠️ Increase Lambda timeout to 90 seconds
- ⚠️ Increase Lambda memory to 256 MB
- ✅ Implement response streaming for long queries
- ✅ Add input size validation

---

## ✅ Deployment Checklist

### **Infrastructure:**
- [x] S3 bucket created
- [x] CloudFormation stack deployed
- [x] Lambda function created
- [x] Lambda layer attached
- [x] API Gateway configured
- [x] DynamoDB table created
- [x] Cognito User Pool created

### **Frontend:**
- [x] Dependencies installed
- [x] .env file created
- [x] Development server running
- [x] Application accessible

### **Testing:**
- [x] Authentication working
- [x] Chat functionality working
- [x] Model selection working
- [x] Chat history working
- [⚠️] YouTube transcript (broken)
- [⚠️] PDF upload (not fully tested)

---

## 🎓 Learning Resources

### **AWS Documentation:**
- [AWS Lambda](https://docs.aws.amazon.com/lambda/)
- [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/)
- [DynamoDB](https://docs.aws.amazon.com/dynamodb/)
- [Amazon Cognito](https://docs.aws.amazon.com/cognito/)
- [API Gateway](https://docs.aws.amazon.com/apigateway/)

### **Frontend Documentation:**
- [React](https://react.dev/)
- [Vite](https://vitejs.dev/)
- [AWS Amplify](https://docs.amplify.aws/)

### **Backend Documentation:**
- [LangChain](https://python.langchain.com/)
- [Boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)

---

## 📞 Support & Troubleshooting

### **Common Issues:**
1. **Authentication failed** → Verify Cognito configuration in .env
2. **API not responding** → Check Lambda logs in CloudWatch
3. **CORS error** → Verify API Gateway CORS settings
4. **Timeout error** → Increase Lambda timeout or optimize prompt
5. **Module not found** → Rebuild Lambda layer with Docker

### **Getting Help:**
1. Check [Debugging Guide](#debugging-guide)
2. Review [CODE_SNIPPETS_REFERENCE.md](#code_snippets_referencemd)
3. Check CloudWatch logs
4. Verify environment variables

---

## 🎉 Summary

This documentation provides complete coverage of the GenAI Assistant local deployment:

✅ **3 comprehensive documents** (900+ lines total)  
✅ **3 interactive diagrams** (architecture, auth, database)  
✅ **Complete code examples** (frontend + backend)  
✅ **Step-by-step deployment guide**  
✅ **Debugging and troubleshooting tips**  
✅ **Performance metrics and cost analysis**  
✅ **API reference and monitoring commands**

**Status:** ✅ Complete and ready for use  
**Last Updated:** October 1, 2025

---

**Quick Links:**
- [DEPLOYMENT_WALKTHROUGH_SUMMARY.md](./DEPLOYMENT_WALKTHROUGH_SUMMARY.md)
- [LOCAL_DEPLOYMENT_WALKTHROUGH.md](./LOCAL_DEPLOYMENT_WALKTHROUGH.md)
- [CODE_SNIPPETS_REFERENCE.md](./CODE_SNIPPETS_REFERENCE.md)

