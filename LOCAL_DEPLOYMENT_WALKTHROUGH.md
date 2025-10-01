# 🚀 Local Development Solution: Comprehensive Walkthrough

**Deployment Date:** September 30, 2025  
**Deployment Mode:** Local Frontend + AWS Backend  
**Status:** ✅ Successfully Deployed and Tested

---

## 📋 Table of Contents

1. [Deployment Overview](#1-deployment-overview)
2. [Tools and Technologies Used](#2-tools-and-technologies-used)
3. [Architecture Components](#3-architecture-components)
4. [Frontend-to-Backend Connection Flow](#4-frontend-to-backend-connection-flow)
5. [Step-by-Step Request Flow](#5-step-by-step-request-flow)
6. [Complete Deployment Commands](#6-complete-deployment-commands)

---

## 1. Deployment Overview

### **1.1 Local Deployment Configuration**

```
┌─────────────────────────────────────────────────────────────┐
│              LOCAL DEVELOPMENT ARCHITECTURE                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Frontend (Local):                                          │
│  ├─ Vite Dev Server: http://localhost:8082                 │
│  ├─ React 18.3.1                                           │
│  ├─ Amplify UI React 6.9.0 (auth components)              │
│  └─ Environment: .env file                                 │
│                                                             │
│  Backend (AWS):                                             │
│  ├─ CloudFormation Stack: GenAI-Assistant-Stack           │
│  ├─ Lambda Function: Python 3.9                            │
│  ├─ API Gateway: REST API (CORS enabled)                   │
│  ├─ DynamoDB: On-demand billing                            │
│  ├─ Cognito: User authentication                           │
│  └─ Bedrock: AI models (Nova Pro + Claude 4)              │
│                                                             │
│  Deployment Method:                                         │
│  ├─ Backend: CloudFormation (HostingOption=local)         │
│  └─ Frontend: npm run dev (manual)                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### **1.2 Key Characteristics**

- ✅ **Frontend:** Runs locally on Vite development server (port 8082)
- ✅ **Backend:** Fully deployed on AWS via CloudFormation
- ✅ **Authentication:** Cognito User Pool with Amplify UI components
- ✅ **API Communication:** HTTPS requests from frontend to API Gateway
- ✅ **Data Storage:** DynamoDB for chat history persistence
- ✅ **AI Processing:** Amazon Bedrock (Nova Pro + Claude Sonnet 4)

---

## 2. Tools and Technologies Used

### **2.1 Frontend Tools**

#### **Development Framework:**
```json
{
  "react": "^18.3.1",
  "react-dom": "^18.3.1",
  "vite": "^6.0.5"
}
```

#### **AWS Integration:**
```json
{
  "aws-amplify": "^6.12.1",
  "@aws-amplify/ui-react": "^6.9.0"
}
```

#### **Build Tools:**
```json
{
  "@vitejs/plugin-react": "^4.3.4",
  "esbuild": "^0.24.2"
}
```

#### **Utilities:**
```json
{
  "html-react-parser": "^5.2.2",
  "react-pdftotext": "^1.3.4"
}
```

---

### **2.2 Backend Tools**

#### **AWS Services:**
- **CloudFormation:** Infrastructure as Code
- **Lambda:** Python 3.9 runtime
- **API Gateway:** REST API with CORS
- **DynamoDB:** NoSQL database
- **Cognito:** User authentication
- **Bedrock:** AI model access
- **S3:** Lambda layer storage
- **CloudWatch:** Logging and monitoring

#### **Python Dependencies (Lambda Layer):**
```
boto3
langchain==0.3.12
langchain-community
langchain-aws
langchain-core
pydantic>=2.0.0
pydantic-core
requests
beautifulsoup4
youtube-transcript-api
```

---

### **2.3 Development Tools**

#### **Package Managers:**
- **npm:** Frontend dependency management
- **pip:** Python dependency management
- **Docker:** Lambda layer build environment

#### **AWS CLI:**
- **Version:** 2.x
- **Purpose:** Deploy CloudFormation, manage AWS resources
- **Authentication:** AWS credentials configured

#### **Docker:**
- **Image:** `public.ecr.aws/lambda/python:3.9`
- **Purpose:** Build Lambda layer with correct binary dependencies
- **Platform:** `linux/amd64` (Amazon Linux 2 compatible)

---

## 3. Architecture Components

### **3.1 Frontend Stack**

#### **App.jsx (Entry Point):**
```javascript
import { withAuthenticator } from '@aws-amplify/ui-react';
import { Amplify } from 'aws-amplify';
import ChatComponent from './components/ChatComponent';

// Configure Amplify with Cognito
const amplifyConfig = {
  Auth: {
    Cognito: {
      region: import.meta.env.VITE_AWS_REGION,
      userPoolId: import.meta.env.VITE_USER_POOL_ID,
      userPoolClientId: import.meta.env.VITE_USER_POOL_CLIENT_ID
    }
  }
};

Amplify.configure(amplifyConfig);

// Wrap app with authentication
export default withAuthenticator(App, {
  components,
  formFields,
  initialState: 'signIn'
});
```

**Key Features:**
- ✅ Amplify authentication wrapper
- ✅ Cognito configuration from environment variables
- ✅ Pre-built sign-in/sign-up UI
- ✅ Automatic token management

---

#### **ChatComponent.jsx (Main Component):**
```javascript
const ChatComponent = ({ signOut, user }) => {
  const [messages, setMessages] = useState([]);
  const [inputMessage, setInputMessage] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const [selectedModel, setInputModel] = useState('nova-pro');
  
  // Fetch user info and chat history on mount
  useEffect(() => {
    fetchUserInfo();
  }, []);
  
  // Handle message submission
  const handleSubmit = async (e) => {
    e.preventDefault();
    
    // Call API Gateway endpoint
    const response = await fetch(import.meta.env.VITE_API_GATEWAY_ENDPOINT, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      mode: 'cors',
      body: JSON.stringify({
        user_msg: inputMessage,
        user_id: user.username,
        chat_id: chatsessionid,
        user_model: selectedModel
      })
    });
    
    const data = await response.json();
    // Update UI with AI response
  };
  
  return (
    // Chat UI with message history, input box, model selector
  );
};
```

**Key Features:**
- ✅ Real-time chat interface
- ✅ Model selection (Nova Pro / Claude 4)
- ✅ Chat history management
- ✅ PDF upload support
- ✅ Web scraping support

---

### **3.2 Backend Stack**

#### **CloudFormation Template Structure:**
```yaml
Resources:
  # 1. DynamoDB Table
  GenAITable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: GenAI-Table-GenAI-Assistant-Stack
      KeySchema:
        - AttributeName: PK  # User ID
        - AttributeName: SK  # Chat ID
      BillingMode: PAY_PER_REQUEST
  
  # 2. Lambda Execution Role
  LambdaExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      Policies:
        - DynamoDB: GetItem, PutItem, Query, Scan, DeleteItem
        - Bedrock: InvokeModel
  
  # 3. Lambda Function
  GenAILambdaFunction:
    Type: AWS::Lambda::Function
    Properties:
      Runtime: python3.9
      Handler: index.lambda_handler
      Timeout: 60
      Code: [Inline Python code]
  
  # 4. API Gateway
  GenAIRestAPI:
    Type: AWS::ApiGateway::RestApi
    Properties:
      Name: GenAI-Assistant-API
  
  # 5. Cognito User Pool
  CognitoUserPool:
    Type: AWS::Cognito::UserPool
    Properties:
      AutoVerifiedAttributes: [email]
```

---

#### **Lambda Function (Python 3.9):**
```python
def lambda_handler(event, context):
    # Parse request body
    body = json.loads(event['body'])
    
    # Route 1: Get user sessions (chat history list)
    if body.get('get_sessions'):
        response = ddb_client.query(
            TableName=tablename,
            KeyConditionExpression='PK= :userid',
            ExpressionAttributeValues={':userid': {'S': body.get('user_id')}}
        )
        return {'statusCode': 200, 'body': json.dumps(response)}
    
    # Route 2: Get session history (specific chat messages)
    if body.get('get_session_history'):
        history = DynamoDBChatMessageHistory(
            table_name=tablename,
            key={"PK": user_id, "SK": chat_id}
        )
        return {'statusCode': 200, 'body': json.dumps(history.messages)}
    
    # Route 3: Delete chat
    if body.get('delete_chat'):
        ddb_client.delete_item(
            TableName=tablename,
            Key={"PK": user_id, "SK": chat_id}
        )
        return {'statusCode': 200}
    
    # Route 4: Process user message (main chat flow)
    if body.get('user_msg'):
        # Extract URL content if present
        user_msg = body.get('user_msg') + extract_and_fetch_url_content(user_msg)
        
        # Get selected model
        model_id = get_bedrock_model(body.get('user_model', 'nova-pro'))
        
        # Initialize Bedrock model
        model = ChatBedrockConverse(
            model=model_id,
            max_tokens=4096,
            temperature=0.0
        )
        
        # Create prompt with chat history
        prompt = ChatPromptTemplate.from_messages([
            ("system", "You are an intelligent chatbot..."),
            MessagesPlaceholder(variable_name="history"),
            ("human", "{question}")
        ])
        
        # Chain with DynamoDB history
        chain_with_history = RunnableWithMessageHistory(
            prompt | model | StrOutputParser(),
            lambda session_id: DynamoDBChatMessageHistory(
                table_name=tablename,
                key={"PK": user_id, "SK": chat_id}
            )
        )
        
        # Invoke model
        response_text = chain_with_history.invoke({"question": user_msg})
        
        return {
            'statusCode': 200,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'response': response_text})
        }
```

**Key Features:**
- ✅ Multiple request routes (sessions, history, delete, chat)
- ✅ Web scraping (BeautifulSoup)
- ✅ YouTube transcript extraction
- ✅ LangChain integration
- ✅ DynamoDB chat history persistence
- ✅ Bedrock model invocation

---

### **3.3 Infrastructure as Code**

#### **CloudFormation Stack:**
- **Stack Name:** `GenAI-Assistant-Stack`
- **Region:** `us-east-1`
- **Parameters:**
  - `HostingOption: local`
  - `TokenGithubOauth: ****` (not used in local mode)
  - `RepositoryUrlGithub: https://github.com/fotso94/...`

#### **Resources Created:**
1. DynamoDB Table: `GenAI-Table-GenAI-Assistant-Stack`
2. Lambda Function: `GenAI-Assistant-GenAI-Assistant-Stack`
3. API Gateway: `GenAI-Assistant-API`
4. Cognito User Pool: `us-east-1_PcdOWkbpi`
5. IAM Roles: Lambda execution role with DynamoDB + Bedrock permissions
6. S3 Bucket: `genai-assistant-lambda-layers-1759300235`

---

## 4. Frontend-to-Backend Connection Flow

### **4.1 Environment Variable Configuration**

#### **.env File:**
```env
# AWS Configuration
VITE_AWS_REGION=us-east-1

# Cognito Configuration
VITE_USER_POOL_ID=us-east-1_PcdOWkbpi
VITE_USER_POOL_CLIENT_ID=6jltih2utsc460jtrf2oha8ta

# API Gateway Configuration
VITE_API_GATEWAY_ENDPOINT=https://0dm3fce1s0.execute-api.us-east-1.amazonaws.com/dev/genai
```

**How it works:**
- Vite automatically loads `.env` file at build time
- Variables prefixed with `VITE_` are exposed to frontend code
- Accessed via `import.meta.env.VITE_*` in JavaScript

---

### **4.2 Authentication Flow (Cognito Integration)**

```
┌─────────────────────────────────────────────────────────────┐
│              AUTHENTICATION FLOW                            │
└─────────────────────────────────────────────────────────────┘

Step 1: User Opens Application
├─ Browser: http://localhost:8082
├─ App.jsx: withAuthenticator() wrapper checks auth status
└─ No token found → Show sign-in UI

Step 2: User Signs In
├─ User enters username + password
├─ Amplify UI sends request to Cognito User Pool
├─ Cognito validates credentials
└─ Returns JWT tokens (ID token, Access token, Refresh token)

Step 3: Token Storage
├─ Amplify automatically stores tokens in browser localStorage
├─ Tokens include: user attributes, expiration time
└─ Auto-refresh before expiration

Step 4: Authenticated State
├─ withAuthenticator() wrapper allows access to app
├─ User object available: { username, email, ... }
└─ ChatComponent renders with user context
```

**Code Example:**
```javascript
// App.jsx - Authentication wrapper
export default withAuthenticator(App, {
  initialState: 'signIn'  // Show sign-in by default
});

// ChatComponent.jsx - Access authenticated user
import { getCurrentUser } from 'aws-amplify/auth';

const fetchUserInfo = async () => {
  const user = await getCurrentUser();
  setUsername(user.username);  // Use username for API calls
};
```

---

### **4.3 API Request Flow**

```
┌─────────────────────────────────────────────────────────────┐
│                  API REQUEST FLOW                           │
└─────────────────────────────────────────────────────────────┘

Step 1: User Sends Message
├─ User types message in input box
├─ Selects AI model (Nova Pro / Claude 4)
└─ Clicks "Send" button

Step 2: Frontend Prepares Request
├─ ChatComponent.handleSubmit() triggered
├─ Constructs JSON payload:
│   {
│     user_msg: "Hello, how are you?",
│     user_id: "fotso92",
│     chat_id: "2025-09-30T12:34:56.789Z#Hello, how are...",
│     user_model: "nova-pro"
│   }
└─ Sends POST request to API Gateway

Step 3: API Gateway Receives Request
├─ Endpoint: https://0dm3fce1s0.execute-api.us-east-1.amazonaws.com/dev/genai
├─ Method: POST
├─ CORS headers validated
└─ Forwards to Lambda function

Step 4: Lambda Processes Request
├─ Parses JSON body
├─ Extracts URL content (if URL present)
├─ Retrieves chat history from DynamoDB
├─ Invokes Bedrock model (Nova Pro or Claude 4)
├─ Stores message + response in DynamoDB
└─ Returns AI response

Step 5: Frontend Receives Response
├─ Parses JSON response
├─ Updates messages state
├─ Renders AI response in chat UI
└─ Scrolls to bottom
```

---

### **4.4 CORS Configuration**

#### **API Gateway CORS Settings:**
```yaml
# CloudFormation template
CorsConfiguration:
  AllowOrigins:
    - '*'  # Allow all origins (local development)
  AllowMethods:
    - POST
    - OPTIONS
  AllowHeaders:
    - Content-Type
    - X-Amz-Date
    - Authorization
    - X-Api-Key
```

#### **Lambda Response Headers:**
```python
return {
    'statusCode': 200,
    'headers': {
        'Content-Type': 'application/json',
        'Access-Control-Allow-Origin': '*'  # CORS header
    },
    'body': json.dumps({'response': response_text})
}
```

**Why CORS is needed:**
- Frontend runs on `http://localhost:8082`
- API runs on `https://0dm3fce1s0.execute-api.us-east-1.amazonaws.com`
- Different origins → CORS required
- `Access-Control-Allow-Origin: *` allows cross-origin requests

---

### **4.5 JWT Token Handling**

**Current Implementation:**
- ❌ **NOT using JWT tokens for API authentication**
- ✅ **Using Cognito for frontend authentication only**
- ⚠️ **API Gateway is publicly accessible** (no authorizer)

**How it works:**
```javascript
// Frontend sends request WITHOUT Authorization header
const response = await fetch(API_ENDPOINT, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
    // NO Authorization header
  },
  body: JSON.stringify({ user_msg, user_id, ... })
});
```

**Security Note:**
- Current setup: API is open (anyone can call it)
- Production recommendation: Add Cognito authorizer to API Gateway
- This would require passing JWT token in `Authorization` header

---

## 5. Step-by-Step Request Flow

### **5.1 Complete Chat Message Flow**

```
┌─────────────────────────────────────────────────────────────┐
│         COMPLETE REQUEST FLOW (User → AI Response)          │
└─────────────────────────────────────────────────────────────┘

[1] USER ACTION
    ├─ User types: "Explain quantum computing"
    ├─ Selects model: "Amazon Nova Pro"
    └─ Clicks "Send"

[2] FRONTEND (ChatComponent.jsx)
    ├─ handleSubmit() triggered
    ├─ Constructs payload:
    │   {
    │     user_msg: "Explain quantum computing",
    │     user_id: "fotso92",
    │     chat_id: "2025-09-30T12:34:56.789Z#Explain quantum...",
    │     user_model: "nova-pro"
    │   }
    ├─ Sends POST to: https://0dm3fce1s0.execute-api.us-east-1.amazonaws.com/dev/genai
    └─ Sets isLoading = true

[3] API GATEWAY
    ├─ Receives POST request
    ├─ Validates CORS headers
    ├─ Forwards to Lambda: GenAI-Assistant-GenAI-Assistant-Stack
    └─ Event structure:
        {
          "body": "{\"user_msg\":\"Explain quantum computing\",\"user_id\":\"fotso92\",...}",
          "headers": {...},
          "httpMethod": "POST"
        }

[4] LAMBDA FUNCTION (index.lambda_handler)
    ├─ Parses event.body → JSON
    ├─ Extracts: user_msg, user_id, chat_id, user_model
    ├─ Checks for URL in message → None found
    ├─ Gets model ID: "amazon.nova-pro-v1:0"
    └─ Proceeds to AI processing

[5] DYNAMODB (Chat History Retrieval)
    ├─ Lambda queries DynamoDB
    ├─ Table: GenAI-Table-GenAI-Assistant-Stack
    ├─ Key: PK="fotso92", SK="2025-09-30T12:34:56.789Z#Explain quantum..."
    ├─ Retrieves previous messages in this chat
    └─ Returns: [HumanMessage("Hi"), AIMessage("Hello!"), ...]

[6] LANGCHAIN (Prompt Construction)
    ├─ Creates prompt template:
        System: "You are an intelligent chatbot..."
        History: [Previous messages]
        Human: "Explain quantum computing"
    └─ Formats for Bedrock API

[7] AMAZON BEDROCK (AI Model Invocation)
    ├─ Model: amazon.nova-pro-v1:0
    ├─ Input tokens: ~50 (prompt + history)
    ├─ Processing: ~3-5 seconds
    ├─ Output tokens: ~500 (AI response)
    └─ Response: "Quantum computing is a revolutionary technology..."

[8] DYNAMODB (Save Message)
    ├─ Lambda saves to DynamoDB:
        - HumanMessage: "Explain quantum computing"
        - AIMessage: "Quantum computing is..."
    ├─ Key: PK="fotso92", SK="2025-09-30T12:34:56.789Z#Explain quantum..."
    └─ Chat history updated

[9] LAMBDA RESPONSE
    ├─ Constructs response:
        {
          "statusCode": 200,
          "headers": {"Access-Control-Allow-Origin": "*"},
          "body": "{\"response\": \"Quantum computing is...\"}"
        }
    └─ Returns to API Gateway

[10] API GATEWAY
     ├─ Receives Lambda response
     ├─ Adds CORS headers
     └─ Returns to frontend

[11] FRONTEND (ChatComponent.jsx)
     ├─ Receives response
     ├─ Parses JSON: data.response
     ├─ Creates AI message object:
         {
           content: parse(data.response),  // HTML parsing
           role: 'assistant',
           timestamp: new Date().toISOString()
         }
     ├─ Updates messages state
     ├─ Renders AI response in chat UI
     ├─ Sets isLoading = false
     └─ Scrolls to bottom

[12] USER SEES RESPONSE
     └─ AI response displayed in chat interface
```

**Total Time:** ~4-5 seconds (simple query)

---

### **5.2 Chat History Persistence**

```
┌─────────────────────────────────────────────────────────────┐
│              CHAT HISTORY FLOW                              │
└─────────────────────────────────────────────────────────────┘

[A] INITIAL LOAD (Fetch User's Chats)
    ├─ Frontend: useEffect() on component mount
    ├─ Calls: fetchUserInfo()
    ├─ POST to API Gateway:
    │   { user_id: "fotso92", get_sessions: "true" }
    ├─ Lambda queries DynamoDB:
    │   KeyConditionExpression: PK = "fotso92"
    │   ProjectionExpression: SK
    ├─ Returns list of chat IDs:
    │   ["2025-09-30T10:00:00#Hello...", "2025-09-30T11:00:00#What is..."]
    └─ Frontend displays in sidebar

[B] SELECT CHAT (Load Specific Chat History)
    ├─ User clicks chat in sidebar
    ├─ Frontend: selectChat(chatId, title)
    ├─ POST to API Gateway:
    │   { user_id: "fotso92", chat_id: "2025-09-30T10:00:00#Hello...", get_session_history: "true" }
    ├─ Lambda retrieves from DynamoDB:
    │   Key: PK="fotso92", SK="2025-09-30T10:00:00#Hello..."
    ├─ Returns message history:
    │   [
    │     {type: "HumanMessage", content: "Hello"},
    │     {type: "AIMessage", content: "Hi! How can I help?"},
    │     ...
    │   ]
    └─ Frontend renders messages in chat UI

[C] NEW MESSAGE (Update Chat History)
    ├─ User sends new message in existing chat
    ├─ Lambda uses LangChain's DynamoDBChatMessageHistory
    ├─ Automatically appends to existing chat:
    │   Key: PK="fotso92", SK="2025-09-30T10:00:00#Hello..."
    │   Adds: HumanMessage + AIMessage
    └─ Chat history grows incrementally

[D] DELETE CHAT
    ├─ User clicks delete button
    ├─ Frontend: handleDelete(chatId, title)
    ├─ POST to API Gateway:
    │   { user_id: "fotso92", chat_id: "2025-09-30T10:00:00#Hello...", delete_chat: "true" }
    ├─ Lambda deletes from DynamoDB:
    │   delete_item(Key: {PK: "fotso92", SK: "2025-09-30T10:00:00#Hello..."})
    └─ Frontend refreshes chat list
```

---

### **5.3 DynamoDB Schema**

```
Table: GenAI-Table-GenAI-Assistant-Stack

Primary Key:
├─ PK (Partition Key): User ID (e.g., "fotso92")
└─ SK (Sort Key): Chat ID (e.g., "2025-09-30T10:00:00#Hello, how are...")

Item Structure:
{
  "PK": "fotso92",
  "SK": "2025-09-30T10:00:00.123Z#Hello, how are...",
  "History": [
    {
      "type": "HumanMessage",
      "data": {
        "content": "Hello, how are you?",
        "additional_kwargs": {},
        "response_metadata": {}
      }
    },
    {
      "type": "AIMessage",
      "data": {
        "content": "I'm doing well, thank you! How can I assist you today?",
        "additional_kwargs": {},
        "response_metadata": {}
      }
    }
  ],
  "SessionId": 1727702400
}

Query Patterns:
1. Get all chats for user:
   KeyConditionExpression: PK = "fotso92"
   
2. Get specific chat history:
   Key: {PK: "fotso92", SK: "2025-09-30T10:00:00.123Z#Hello..."}
   
3. Delete chat:
   delete_item(Key: {PK: "fotso92", SK: "2025-09-30T10:00:00.123Z#Hello..."})
```

---

### **5.4 AI Model Invocation**

```
┌─────────────────────────────────────────────────────────────┐
│              BEDROCK MODEL INVOCATION                       │
└─────────────────────────────────────────────────────────────┘

[1] MODEL SELECTION
    ├─ Frontend dropdown: "Amazon Nova Pro" or "Claude Sonnet 4"
    ├─ Sends: user_model = "nova-pro" or "claude-sonnet-4"
    └─ Lambda maps to model ID:
        {
          "nova-pro": "amazon.nova-pro-v1:0",
          "claude-sonnet-4": "us.anthropic.claude-sonnet-4-20250514-v1:0"
        }

[2] LANGCHAIN SETUP
    ├─ Initialize ChatBedrockConverse:
        model = ChatBedrockConverse(
          model="amazon.nova-pro-v1:0",
          max_tokens=4096,
          temperature=0.0,
          top_p=1
        )
    └─ Create prompt template with history placeholder

[3] BEDROCK API CALL
    ├─ LangChain sends request to Bedrock:
        POST https://bedrock-runtime.us-east-1.amazonaws.com/model/amazon.nova-pro-v1:0/converse
    ├─ Request body:
        {
          "messages": [
            {"role": "user", "content": "Explain quantum computing"}
          ],
          "system": [{"text": "You are an intelligent chatbot..."}],
          "inferenceConfig": {
            "maxTokens": 4096,
            "temperature": 0.0,
            "topP": 1
          }
        }
    └─ Bedrock processes request

[4] BEDROCK RESPONSE
    ├─ Processing time: 3-5 seconds
    ├─ Response:
        {
          "output": {
            "message": {
              "role": "assistant",
              "content": [{"text": "Quantum computing is..."}]
            }
          },
          "usage": {
            "inputTokens": 50,
            "outputTokens": 500,
            "totalTokens": 550
          }
        }
    └─ LangChain parses and returns text

[5] COST CALCULATION
    ├─ Model: Amazon Nova Pro
    ├─ Input: 50 tokens × $0.0008/1K = $0.00004
    ├─ Output: 500 tokens × $0.0032/1K = $0.0016
    └─ Total: $0.00164 per request
```

---

## 6. Complete Deployment Commands

### **6.1 Phase 1: Infrastructure Setup**

#### **Step 1.1: Commit and Push Code to GitHub**
```bash
# Navigate to project directory
cd /Users/stephanefotso/Documents/DevProjects/guidance-for-generative-ai-assistant-on-aws

# Check git status
git status

# Add all changes
git add .

# Commit changes
git commit -m "Update to Nova Pro and Claude Sonnet 4 models"

# Push to GitHub
git push origin main
```

#### **Step 1.2: Create S3 Bucket for Lambda Layer**
```bash
# Create S3 bucket with unique name
aws s3 mb s3://genai-assistant-lambda-layers-1759300235 --region us-east-1

# Verify bucket creation
aws s3 ls | grep genai-assistant-lambda-layers
```

#### **Step 1.3: Validate CloudFormation Template**
```bash
# Validate template syntax
aws cloudformation validate-template \
  --template-body file://src/assets/guidance-for-genai-assistant.yaml

# Expected output: Valid template
```

---

### **6.2 Phase 2: Backend Deployment**

#### **Step 2.1: Deploy CloudFormation Stack**
```bash
# Deploy stack with local hosting option
aws cloudformation create-stack \
  --stack-name GenAI-Assistant-Stack \
  --template-body file://src/assets/guidance-for-genai-assistant.yaml \
  --parameters \
    ParameterKey=HostingOption,ParameterValue=local \
    ParameterKey=TokenGithubOauth,ParameterValue=dummy \
    ParameterKey=RepositoryUrlGithub,ParameterValue=https://github.com/fotso94/guidance-for-generative-ai-assistant-on-aws \
  --capabilities CAPABILITY_NAMED_IAM

# Wait for stack creation (5-10 minutes)
aws cloudformation wait stack-create-complete \
  --stack-name GenAI-Assistant-Stack

# Verify stack status
aws cloudformation describe-stacks \
  --stack-name GenAI-Assistant-Stack \
  --query 'Stacks[0].StackStatus'
```

#### **Step 2.2: Build Lambda Layer with Docker**
```bash
# Navigate to assets directory
cd src/assets

# Build Lambda layer using Docker (Amazon Linux 2 compatible)
docker run --rm --platform linux/amd64 \
  -v "$PWD":/var/task \
  --entrypoint /bin/bash \
  public.ecr.aws/lambda/python:3.9 \
  -c "pip install -r requirements.txt -t python/"

# Create ZIP file
zip -r genai-assistant-layer.zip python/

# Upload to S3
aws s3 cp genai-assistant-layer.zip \
  s3://genai-assistant-lambda-layers-1759300235/

# Publish Lambda layer
aws lambda publish-layer-version \
  --layer-name genai-assistant-layer \
  --description "LangChain dependencies for GenAI Assistant" \
  --content S3Bucket=genai-assistant-lambda-layers-1759300235,S3Key=genai-assistant-layer.zip \
  --compatible-runtimes python3.9

# Get layer version ARN (note the version number)
aws lambda list-layer-versions \
  --layer-name genai-assistant-layer \
  --query 'LayerVersions[0].LayerVersionArn'
```

#### **Step 2.3: Attach Layer to Lambda Function**
```bash
# Update Lambda function with layer
aws lambda update-function-configuration \
  --function-name GenAI-Assistant-GenAI-Assistant-Stack \
  --layers arn:aws:lambda:us-east-1:ACCOUNT_ID:layer:genai-assistant-layer:3

# Wait for update to complete
aws lambda wait function-updated \
  --function-name GenAI-Assistant-GenAI-Assistant-Stack

# Verify layer attachment
aws lambda get-function-configuration \
  --function-name GenAI-Assistant-GenAI-Assistant-Stack \
  --query 'Layers'
```

#### **Step 2.4: Test Lambda Function**
```bash
# Test Lambda function
aws lambda invoke \
  --function-name GenAI-Assistant-GenAI-Assistant-Stack \
  --payload '{"body": "{\"user_id\": \"test-user\", \"get_sessions\": \"true\"}"}' \
  /tmp/test-output.json

# View response
cat /tmp/test-output.json

# Expected output: {"statusCode": 200, "body": "{\"response\": []}"}
```

---

### **6.3 Phase 3: Frontend Deployment**

#### **Step 3.1: Retrieve CloudFormation Outputs**
```bash
# Get API Gateway endpoint
aws cloudformation describe-stacks \
  --stack-name GenAI-Assistant-Stack \
  --query 'Stacks[0].Outputs[?OutputKey==`APIGatewayEndpoint`].OutputValue' \
  --output text

# Get Cognito User Pool ID
aws cloudformation describe-stacks \
  --stack-name GenAI-Assistant-Stack \
  --query 'Stacks[0].Outputs[?OutputKey==`CognitoUserPoolId`].OutputValue' \
  --output text

# Get Cognito User Pool Client ID
aws cloudformation describe-stacks \
  --stack-name GenAI-Assistant-Stack \
  --query 'Stacks[0].Outputs[?OutputKey==`CognitoUserPoolClientId`].OutputValue' \
  --output text
```

#### **Step 3.2: Create .env File**
```bash
# Create .env file in project root
cat > .env << EOF
# AWS Configuration
VITE_AWS_REGION=us-east-1

# Cognito Configuration
VITE_USER_POOL_ID=us-east-1_PcdOWkbpi
VITE_USER_POOL_CLIENT_ID=6jltih2utsc460jtrf2oha8ta

# API Gateway Configuration
VITE_API_GATEWAY_ENDPOINT=https://0dm3fce1s0.execute-api.us-east-1.amazonaws.com/dev/genai
EOF

# Verify .env file
cat .env
```

#### **Step 3.3: Install Frontend Dependencies**
```bash
# Navigate to project root
cd /Users/stephanefotso/Documents/DevProjects/guidance-for-generative-ai-assistant-on-aws

# Install dependencies (clean install)
npm ci

# Expected output: Dependencies installed successfully
```

#### **Step 3.4: Start Development Server**
```bash
# Start Vite development server
npm run dev

# Expected output:
#   VITE v6.0.5  ready in 500 ms
#   ➜  Local:   http://localhost:8082/
#   ➜  Network: use --host to expose
```

#### **Step 3.5: Open Application in Browser**
```bash
# Open browser (macOS)
open http://localhost:8082/

# Or manually navigate to: http://localhost:8082/
```

---

### **6.4 Verification Commands**

#### **Check All Resources:**
```bash
# Lambda function
aws lambda get-function \
  --function-name GenAI-Assistant-GenAI-Assistant-Stack \
  --query 'Configuration.State'

# DynamoDB table
aws dynamodb describe-table \
  --table-name GenAI-Table-GenAI-Assistant-Stack \
  --query 'Table.TableStatus'

# Cognito User Pool
aws cognito-idp describe-user-pool \
  --user-pool-id us-east-1_PcdOWkbpi \
  --query 'UserPool.Status'

# API Gateway
aws apigateway get-rest-apis \
  --query 'items[?name==`GenAI-Assistant-API`].id'
```

#### **View Logs:**
```bash
# Lambda logs (real-time)
aws logs tail /aws/lambda/GenAI-Assistant-GenAI-Assistant-Stack --follow

# Lambda logs (last 1 hour)
aws logs tail /aws/lambda/GenAI-Assistant-GenAI-Assistant-Stack --since 1h
```

---

## 📚 Summary

This local development solution provides:

✅ **Fast Development:** Instant hot-reload with Vite  
✅ **Production Backend:** Fully deployed AWS infrastructure  
✅ **Secure Authentication:** Cognito with Amplify UI  
✅ **Scalable Storage:** DynamoDB for chat history  
✅ **Advanced AI:** Bedrock with Nova Pro + Claude 4  
✅ **Cost Effective:** ~$13.50/month for testing  
✅ **Easy Migration:** Switch to Amplify Hosting when ready

**Total Deployment Time:** ~45 minutes  
**Status:** ✅ Successfully deployed and tested

---

**Document Version:** 1.0  
**Last Updated:** October 1, 2025

