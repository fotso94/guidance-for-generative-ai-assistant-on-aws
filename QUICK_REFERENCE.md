# GenAI Assistant - Quick Reference Guide

## 📦 Project Structure

```
guidance-for-generative-ai-assistant-on-aws/
├── src/
│   ├── App.jsx                          # Main app with auth wrapper
│   ├── main.jsx                         # React entry point
│   ├── components/
│   │   ├── ChatComponent.jsx            # Main chat UI (580 lines)
│   │   ├── ImageUpload.jsx              # File upload component
│   │   ├── css_file.css                 # Chat styles
│   │   └── main_css.css                 # Global styles
│   ├── assets/
│   │   ├── guidance-for-genai-assistant.yaml  # CloudFormation template
│   │   ├── genai-assistant-lambda-function.zip
│   │   └── genai-assistant-backend_layer.zip
│   └── static/
│       ├── loading-dots.svg
│       └── loading-circles.svg
├── amplify/
│   ├── backend.ts                       # Amplify backend config
│   ├── auth/resource.ts                 # Auth configuration
│   └── data/resource.ts                 # Data schema (unused)
├── package.json                         # Dependencies
├── vite.config.js                       # Vite configuration
└── README.md                            # Documentation

```

---

## 🔑 Environment Variables

### For Local Development (.env file)
```bash
VITE_IDENTITY_POOL_ID="us-east-1:xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
VITE_AWS_REGION="us-east-1"
VITE_USER_POOL_ID="us-east-1_xxxxxxxxx"
VITE_USER_POOL_CLIENT_ID="xxxxxxxxxxxxxxxxxxxxxxxxxx"
VITE_API_GATEWAY_ENDPOINT="https://xxxxxxxxxx.execute-api.us-east-1.amazonaws.com/dev/genai"
```

### For Amplify Hosting (Auto-configured)
Set in CloudFormation template, automatically injected during build.

---

## 🚀 Quick Start Commands

### Local Development
```bash
# Install dependencies
npm ci

# Start dev server (localhost:8080)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint
```

### AWS Deployment
```bash
# Deploy CloudFormation stack
aws cloudformation create-stack \
  --stack-name GenAI-Assistant \
  --template-body file://guidance-for-genai-assistant.yaml \
  --parameters \
    ParameterKey=HostingOption,ParameterValue=Amplify \
    ParameterKey=TokenGithubOauth,ParameterValue=YOUR_TOKEN \
    ParameterKey=RepositoryUrlGithub,ParameterValue=YOUR_REPO_URL \
  --capabilities CAPABILITY_NAMED_IAM

# Check stack status
aws cloudformation describe-stacks --stack-name GenAI-Assistant

# Delete stack (cleanup)
aws cloudformation delete-stack --stack-name GenAI-Assistant
```

---

## 📡 API Reference

### Endpoint
```
POST https://{api-id}.execute-api.{region}.amazonaws.com/dev/genai
```

### Request Types

#### 1. Get User Sessions (Chat History List)
```json
{
  "user_id": "john_doe",
  "get_sessions": "true"
}
```
**Response:**
```json
{
  "response": [
    "2025-01-15T10:30:00.000Z#Summarize AWS services...",
    "2025-01-14T15:20:00.000Z#How to deploy Lambda..."
  ]
}
```

#### 2. Get Specific Chat History
```json
{
  "user_id": "john_doe",
  "chat_id": "2025-01-15T10:30:00.000Z#Summarize AWS services...",
  "get_session_history": "true"
}
```
**Response:**
```json
{
  "response": [
    {"type": "HumanMessage", "content": "Summarize AWS services"},
    {"type": "AIMessage", "content": "AWS offers..."}
  ]
}
```

#### 3. Send Message
```json
{
  "user_id": "john_doe",
  "chat_id": "2025-01-15T10:30:00.000Z#Summarize AWS services...",
  "user_msg": "What is Amazon Bedrock?",
  "user_model": "nova-micro"
}
```
**Response:**
```json
{
  "response": "Amazon Bedrock is a fully managed service..."
}
```

#### 4. Delete Chat
```json
{
  "user_id": "john_doe",
  "chat_id": "2025-01-15T10:30:00.000Z#Summarize AWS services...",
  "delete_chat": "true"
}
```
**Response:**
```json
{
  "response": {
    "ResponseMetadata": {...}
  }
}
```

---

## 🧩 Key Components Breakdown

### ChatComponent.jsx - State Variables

| State | Type | Purpose |
|-------|------|---------|
| `messages` | Array | Current chat messages |
| `chatHistory` | Array | List of all user chats |
| `selectedChat` | String | Active chat ID |
| `selectedTitle` | String | Active chat title |
| `sessionId` | String | New chat timestamp ID |
| `inputMessage` | String | User input text |
| `pdfText` | String | Extracted PDF content |
| `inputModel` | String | Selected AI model |
| `isLoading` | Boolean | Message sending state |
| `isChatLoading` | Boolean | Chat history loading |
| `fileError` | String | File upload error |
| `hoveredId` | String | Hovered chat for delete |

### ChatComponent.jsx - Key Functions

| Function | Purpose | Parameters |
|----------|---------|------------|
| `fetchUserInfo()` | Load user's chat history on mount | None |
| `fetch_sessions(user_id)` | Get all chat sessions | user_id |
| `fetch_session_history(userid, chatid)` | Get messages for specific chat | userid, chatid |
| `handleSubmit(e)` | Send message to Lambda | event |
| `handleFileChange(file)` | Process PDF upload | file |
| `selectChat(chatId, title)` | Switch to different chat | chatId, title |
| `startNewChat()` | Create new conversation | None |
| `handleDelete(e, chatid, title)` | Delete chat with confirmation | event, chatid, title |

---

## 🔧 Lambda Function Reference

### Helper Functions

#### `get_bedrock_model(user_model)`
Maps user-friendly model names to Bedrock model IDs.
```python
Input: "nova-micro" or "claude-sonnet-35"
Output: "us.amazon.nova-micro-v1:0" or "us.anthropic.claude-3-5-sonnet-20241022-v2:0"
Default: Nova Micro
```

#### `extract_and_fetch_url_content(user_msg)`
Extracts URLs from message and fetches content.
```python
Input: "Summarize https://example.com"
Output: Cleaned text content from webpage
Supports: Regular websites, YouTube videos
```

#### `get_youtube_transcript(url)`
Extracts transcript from YouTube videos.
```python
Input: "https://www.youtube.com/watch?v=VIDEO_ID"
Output: Full video transcript as text
```

### LangChain Configuration

```python
# Model Setup
model = ChatBedrockConverse(
    model=model_id,
    max_tokens=4096,
    temperature=0.0,
    top_p=1,
    stop_sequences=["\n\nHuman"]
)

# Prompt Template
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are an intelligent chatbot..."),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{question}")
])

# Chain with History
chain_with_history = RunnableWithMessageHistory(
    chain,
    lambda session_id: DynamoDBChatMessageHistory(
        table_name=tablename,
        session_id=sessionid,
        key={"PK": user_id, "SK": chat_id}
    ),
    input_messages_key="question",
    history_messages_key="history"
)
```

---

## 🗄️ DynamoDB Schema

### Table Structure
```
Table Name: GenAI-Table-{StackName}
Billing Mode: PAY_PER_REQUEST
```

### Key Schema
```
PK (Partition Key): user_id (String)
SK (Sort Key): chat_id#title (String)
```

### Example Item
```json
{
  "PK": "john_doe",
  "SK": "2025-01-15T10:30:00.000Z#Summarize AWS services...",
  "History": [
    {
      "type": "HumanMessage",
      "data": {
        "content": "Summarize AWS services",
        "additional_kwargs": {}
      }
    },
    {
      "type": "AIMessage",
      "data": {
        "content": "AWS offers...",
        "additional_kwargs": {}
      }
    }
  ]
}
```

### Access Patterns
```python
# Get all chats for user
response = ddb_client.query(
    TableName=tablename,
    KeyConditionExpression='PK = :userid',
    ExpressionAttributeValues={':userid': {'S': user_id}},
    ProjectionExpression="SK"
)

# Get specific chat
response = DynamoDBChatMessageHistory(
    table_name=tablename,
    session_id=sessionid,
    key={"PK": user_id, "SK": chat_id}
)

# Delete chat
response = ddb_client.delete_item(
    TableName=tablename,
    Key={"PK": {'S': user_id}, "SK": {'S': chat_id}}
)
```

---

## 🎨 Frontend Component Hierarchy

```
App.jsx (withAuthenticator)
└── ChatComponent.jsx
    ├── Navigation Sidebar
    │   ├── New Chat Button
    │   └── Chat History List
    │       └── Chat Item (with delete on hover)
    ├── Messages Container
    │   ├── Welcome Message (if no messages)
    │   └── Message List
    │       ├── User Message
    │       └── AI Message (HTML parsed)
    └── Input Form
        ├── Model Selector (Nova/Claude)
        ├── Text Input
        ├── ImageUpload (PDF/media)
        └── Send Button
```

---

## 🔐 IAM Permissions Summary

### Lambda Execution Role
```yaml
DynamoDB:
  - GetItem
  - PutItem
  - UpdateItem
  - DeleteItem
  - Query
  - Scan
  Resource: GenAI-Table ARN only

Bedrock:
  - InvokeModel
  - InvokeModelWithResponseStream
  Resource:
    - anthropic.claude-3-5-sonnet-20241022-v2:0
    - amazon.nova-micro-v1:0

CloudWatch:
  - CreateLogGroup
  - CreateLogStream
  - PutLogEvents
  Resource: /aws/lambda/GenAI-Assistant-*
```

### Amplify Service Role (if using Amplify)
```yaml
Amplify:
  - GetApp, GetBranch, UpdateApp, UpdateBranch
S3:
  - PutObject, GetObject, ListBucket (Amplify buckets only)
CloudFront:
  - CreateInvalidation
Lambda:
  - InvokeFunction (GenAI Lambda only)
```

---

## 📊 Monitoring & Logging

### CloudWatch Log Groups
```
/aws/lambda/GenAI-Assistant-{StackName}
/aws/apigateway/GenAI-API-{StackName}
```

### Key Metrics to Monitor
- Lambda invocations & errors
- Lambda duration (should be < 60s)
- API Gateway 4xx/5xx errors
- DynamoDB read/write capacity
- Bedrock token usage
- Cognito sign-ups & logins

### Sample CloudWatch Insights Queries

**Lambda Errors:**
```
fields @timestamp, @message
| filter @message like /Error/
| sort @timestamp desc
| limit 20
```

**API Gateway Latency:**
```
fields @timestamp, requestTime, status, responseLength
| filter status >= 400
| sort @timestamp desc
```

---

## 🐛 Common Issues & Solutions

### Issue: "CORS Error"
**Solution:** Verify API Gateway CORS configuration and ensure frontend uses correct endpoint.

### Issue: "Bedrock Model Not Found"
**Solution:** Check model access granted in Bedrock console for your region.

### Issue: "DynamoDB Access Denied"
**Solution:** Verify Lambda execution role has correct permissions and table name matches.

### Issue: "PDF Upload Fails"
**Solution:** Check file size (max 200KB) and file type (.pdf only for PDFs).

### Issue: "Lambda Timeout"
**Solution:** Increase timeout in CloudFormation (currently 60s) or optimize web scraping.

### Issue: "Amplify Build Fails"
**Solution:** Check environment variables, GitHub token permissions, and build logs.

---

## 📝 File Size Limits

| File Type | Max Size | Purpose |
|-----------|----------|---------|
| PDF | 200 KB | Document summarization |
| MP3 | 10 MB | Audio processing (future) |
| MOV | 50 MB | Video processing (future) |
| MP4 | 50 MB | Video processing (future) |

**Note:** MP3/MOV/MP4 are accepted but not currently processed by Lambda.

---

## 🔄 Deployment Checklist

### Pre-Deployment
- [ ] AWS account created
- [ ] Bedrock model access requested (Nova Micro, Claude 3.5 Sonnet)
- [ ] S3 bucket created for Lambda code
- [ ] Lambda function & layer uploaded to S3
- [ ] GitHub repo forked (if using Amplify)
- [ ] GitHub access token created (if using Amplify)

### Deployment
- [ ] CloudFormation template updated with S3 bucket name
- [ ] CloudFormation stack deployed
- [ ] All resources created successfully (check Outputs)
- [ ] Amplify build completed (if using Amplify)
- [ ] Environment variables verified

### Post-Deployment
- [ ] User signup tested
- [ ] Email verification tested
- [ ] Login tested
- [ ] Message sending tested
- [ ] PDF upload tested
- [ ] URL scraping tested
- [ ] Chat history tested
- [ ] Delete chat tested
- [ ] Model switching tested

### Production Hardening
- [ ] API Gateway authorizer added
- [ ] Rate limiting configured
- [ ] CloudWatch alarms set up
- [ ] Cost anomaly detection enabled
- [ ] Backup strategy defined
- [ ] Documentation completed

---

## 💡 Tips & Best Practices

1. **Use Nova Micro by default** - It's cheaper and faster for most queries
2. **Monitor Bedrock costs** - Set up billing alerts
3. **Keep PDFs small** - 200KB limit is enforced client-side only
4. **Test web scraping** - Some sites block scraping
5. **Enable CloudWatch Insights** - For better debugging
6. **Use DynamoDB on-demand** - Good for variable traffic
7. **Set up CloudWatch alarms** - For Lambda errors and API Gateway 5xx
8. **Implement rate limiting** - Prevent abuse in production
9. **Add API Gateway authorizer** - For production security
10. **Regular backups** - Enable DynamoDB point-in-time recovery

---

## 📞 Support Resources

- **AWS Documentation:** https://docs.aws.amazon.com/
- **Bedrock Pricing:** https://aws.amazon.com/bedrock/pricing/
- **LangChain Docs:** https://python.langchain.com/
- **React Docs:** https://react.dev/
- **Vite Docs:** https://vitejs.dev/
- **AWS Support:** https://console.aws.amazon.com/support/

---

*Last Updated: 2025-01-15*

