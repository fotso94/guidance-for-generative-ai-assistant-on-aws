# 📝 Code Snippets Reference Guide

**Quick reference for key code patterns in the GenAI Assistant application**

---

## 🔐 Authentication Code

### **App.jsx - Amplify Configuration**

```javascript
import { Amplify } from 'aws-amplify';
import { withAuthenticator } from '@aws-amplify/ui-react';
import '@aws-amplify/ui-react/styles.css';

// Configure Amplify with Cognito
const amplifyConfig = {
  Auth: {
    Cognito: {
      region: import.meta.env.VITE_AWS_REGION,
      userPoolId: import.meta.env.VITE_USER_POOL_ID,
      userPoolClientId: import.meta.env.VITE_USER_POOL_CLIENT_ID,
      identityPoolId: import.meta.env.VITE_IDENTITY_POOL_ID
    }
  }
};

Amplify.configure(amplifyConfig);

// Wrap app with authentication
export default withAuthenticator(App, {
  components: {
    Header() {
      return <h1>GenAI Assistant</h1>;
    }
  },
  formFields: {
    signIn: {
      username: { placeholder: 'Enter your username' }
    }
  },
  initialState: 'signIn'
});
```

---

### **ChatComponent.jsx - Get Authenticated User**

```javascript
import { getCurrentUser } from 'aws-amplify/auth';

const ChatComponent = ({ signOut, user }) => {
  const [username, setUsername] = useState('');
  
  useEffect(() => {
    fetchUserInfo();
  }, []);
  
  const fetchUserInfo = async () => {
    try {
      const currentUser = await getCurrentUser();
      setUsername(currentUser.username);
      console.log('Authenticated user:', currentUser.username);
    } catch (error) {
      console.error('Error fetching user info:', error);
    }
  };
  
  return (
    <div>
      <p>Welcome, {username}!</p>
      <button onClick={signOut}>Sign Out</button>
    </div>
  );
};
```

---

## 💬 Chat Message Handling

### **ChatComponent.jsx - Send Message to API**

```javascript
const handleSubmit = async (e) => {
  e.preventDefault();
  
  if (!inputMessage.trim()) return;
  
  // Create user message object
  const userMessage = {
    content: inputMessage,
    role: 'user',
    timestamp: new Date().toISOString(),
  };
  
  // Update UI immediately
  setMessages(prevMessages => [...prevMessages, userMessage]);
  setInputMessage('');
  setIsLoading(true);
  
  try {
    // Call API Gateway endpoint
    const response = await fetch(import.meta.env.VITE_API_GATEWAY_ENDPOINT, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      mode: 'cors',
      body: JSON.stringify({
        user_msg: inputMessage + ' ' + pdfText,  // Include PDF text if uploaded
        user_id: user.username,
        chat_id: chatsessionid,
        user_model: inputModel  // 'nova-pro' or 'claude-sonnet-4'
      })
    });
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    
    const data = await response.json();
    
    // Create AI message object
    const aiMessage = {
      content: parse(data.response),  // Parse HTML response
      role: 'assistant',
      timestamp: new Date().toISOString(),
    };
    
    // Update UI with AI response
    setMessages(prevMessages => [...prevMessages, aiMessage]);
    
  } catch (error) {
    console.error('Error sending message:', error);
    
    // Show error message to user
    const errorMessage = {
      content: `Error: ${error.message}`,
      role: 'error',
      timestamp: new Date().toISOString(),
    };
    setMessages(prevMessages => [...prevMessages, errorMessage]);
    
  } finally {
    setIsLoading(false);
    setPdfText('');  // Clear PDF text after sending
  }
};
```

---

### **ChatComponent.jsx - Fetch User's Chat Sessions**

```javascript
const fetch_sessions = async (user_id) => {
  try {
    const response = await fetch(import.meta.env.VITE_API_GATEWAY_ENDPOINT, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      mode: 'cors',
      body: JSON.stringify({
        user_id: user_id,
        get_sessions: 'true'
      })
    });
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    
    const data = await response.json();
    const session_list = data.response;
    
    console.log('User sessions:', session_list);
    return session_list;
    
  } catch (error) {
    console.error('Error fetching sessions:', error);
    return [];
  }
};
```

---

### **ChatComponent.jsx - Load Specific Chat History**

```javascript
const selectChat = async (chatId, title) => {
  try {
    setChatsessionid(chatId);
    setChattitle(title);
    
    const response = await fetch(import.meta.env.VITE_API_GATEWAY_ENDPOINT, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      mode: 'cors',
      body: JSON.stringify({
        user_id: user.username,
        chat_id: chatId,
        get_session_history: 'true'
      })
    });
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    
    const data = await response.json();
    const history = data.response;
    
    // Convert history to message format
    const formattedMessages = history.map(msg => ({
      content: parse(msg.content),
      role: msg.type === 'HumanMessage' ? 'user' : 'assistant',
      timestamp: new Date().toISOString()
    }));
    
    setMessages(formattedMessages);
    
  } catch (error) {
    console.error('Error loading chat history:', error);
  }
};
```

---

### **ChatComponent.jsx - Delete Chat**

```javascript
const handleDelete = async (chatId, title) => {
  if (!confirm(`Delete chat: "${title}"?`)) return;
  
  try {
    const response = await fetch(import.meta.env.VITE_API_GATEWAY_ENDPOINT, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      mode: 'cors',
      body: JSON.stringify({
        user_id: user.username,
        chat_id: chatId,
        delete_chat: 'true'
      })
    });
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    
    console.log('Chat deleted successfully');
    
    // Refresh chat list
    const updatedSessions = await fetch_sessions(user.username);
    setSessions(updatedSessions);
    
    // Clear current chat if it was deleted
    if (chatId === chatsessionid) {
      setMessages([]);
      setChatsessionid('');
      setChattitle('');
    }
    
  } catch (error) {
    console.error('Error deleting chat:', error);
  }
};
```

---

## 🐍 Lambda Function Code

### **Lambda Handler - Main Entry Point**

```python
import json
import os
import time
import boto3
from langchain_aws import ChatBedrockConverse
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables.history import RunnableWithMessageHistory
from langchain_community.chat_message_histories import DynamoDBChatMessageHistory

def lambda_handler(event, context):
    try:
        tablename = os.getenv('table_name')
        sessionid = lambda: int(time.time())
        
        print("Received event:", json.dumps(event, indent=2))
        
        # Parse request body
        if isinstance(event.get('body'), str):
            body = json.loads(event['body'])
        else:
            return {"statusCode": 400, "body": "Invalid request body"}
        
        # Route 1: Get user sessions
        if body.get('get_sessions') == 'true' and body.get('user_id'):
            return handle_get_sessions(tablename, body.get('user_id'))
        
        # Route 2: Get session history
        if body.get('get_session_history') == 'true' and body.get('user_id') and body.get('chat_id'):
            return handle_get_session_history(tablename, body.get('user_id'), body.get('chat_id'))
        
        # Route 3: Delete chat
        if body.get('delete_chat') == 'true' and body.get('user_id') and body.get('chat_id'):
            return handle_delete_chat(tablename, body.get('user_id'), body.get('chat_id'))
        
        # Route 4: Process user message
        if body.get('user_msg') and body.get('user_id') and body.get('chat_id'):
            return handle_user_message(tablename, sessionid, body)
        
        return {"statusCode": 400, "body": "Invalid request parameters"}
        
    except Exception as e:
        print(f"Error in lambda_handler: {str(e)}")
        return {
            'statusCode': 500,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'error': str(e)})
        }
```

---

### **Lambda - Get User Sessions**

```python
def handle_get_sessions(tablename, user_id):
    """Retrieve list of chat sessions for a user"""
    try:
        ddb_client = boto3.client('dynamodb')
        
        response = ddb_client.query(
            TableName=tablename,
            KeyConditionExpression='PK = :userid',
            ExpressionAttributeValues={':userid': {'S': user_id}},
            ProjectionExpression='SK'
        )
        
        # Extract chat IDs from response
        user_sessions = [item["SK"]["S"] for item in response.get("Items", [])]
        
        return {
            'statusCode': 200,
            'headers': {
                'Content-Type': 'application/json',
                'Access-Control-Allow-Origin': '*'
            },
            'body': json.dumps({'response': user_sessions})
        }
        
    except Exception as e:
        print(f"Error in handle_get_sessions: {str(e)}")
        return {
            'statusCode': 500,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'error': str(e)})
        }
```

---

### **Lambda - Process User Message**

```python
def handle_user_message(tablename, sessionid, body):
    """Process user message and invoke AI model"""
    try:
        user_id = body.get('user_id')
        chat_id = body.get('chat_id')
        user_msg = body.get('user_msg')
        user_model = body.get('user_model', 'nova-pro')
        
        # Extract URL content if present
        url_content = extract_and_fetch_url_content(user_msg)
        if url_content:
            user_msg = user_msg + " " + url_content
        
        # Get Bedrock model ID
        model_id = get_bedrock_model(user_model)
        print(f"Using model: {model_id}")
        
        # Initialize Bedrock model
        model = ChatBedrockConverse(
            model=model_id,
            max_tokens=4096,
            temperature=0.0,
            top_p=1,
            stop_sequences=["\n\nHuman"],
            verbose=True
        )
        
        # Create prompt template
        prompt = ChatPromptTemplate.from_messages([
            ("system", """You are an intelligent chatbot helping users on their query. 
            You can also parse input web URL and summarize them. 
            Always format your response using HTML elements without HTML body tags. 
            When generating comparisons, prepare output in HTML table format.
            For any technical guidance, draft your response in sections like 
            Pre-requisites, solution overview, detailed steps, conclusion etc. 
            Add reference web documents but make sure they are accessible over internet.
            When a webpage URL or long text is given by user, summarize that in your 
            response and conclusion or suggested next steps."""),
            MessagesPlaceholder(variable_name="history"),
            ("human", "{question}"),
        ])
        
        # Create chain with output parser
        output_parser = StrOutputParser()
        chain = prompt | model | output_parser
        
        # Create DynamoDB key
        my_key = {
            "PK": user_id,
            "SK": chat_id,
        }
        
        # Chain with message history
        chain_with_history = RunnableWithMessageHistory(
            chain,
            lambda session_id: DynamoDBChatMessageHistory(
                table_name=tablename,
                session_id=sessionid,
                key=my_key
            ),
            input_messages_key="question",
            history_messages_key="history",
        )
        
        # Invoke model
        config = {"configurable": {"session_id": sessionid}}
        response_text = chain_with_history.invoke({"question": user_msg}, config=config)
        
        return {
            'statusCode': 200,
            'headers': {
                'Content-Type': 'application/json',
                'Access-Control-Allow-Origin': '*'
            },
            'body': json.dumps({'response': response_text})
        }
        
    except Exception as e:
        print(f"Error in handle_user_message: {str(e)}")
        return {
            'statusCode': 500,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'error': str(e)})
        }
```

---

### **Lambda - Model Selection**

```python
def get_bedrock_model(user_model):
    """Map user-friendly model name to Bedrock model ID"""
    model_mapping = {
        "claude-sonnet-4": "us.anthropic.claude-sonnet-4-20250514-v1:0",
        "nova-pro": "amazon.nova-pro-v1:0"
    }
    
    # Default to Nova Pro if model not found
    return model_mapping.get(user_model.lower(), "amazon.nova-pro-v1:0")
```

---

### **Lambda - Web Scraping**

```python
import requests
from bs4 import BeautifulSoup
from urllib.parse import urlparse
import re

def extract_and_fetch_url_content(user_msg):
    """Scans message for URLs and returns webpage content if found"""
    
    # URL pattern matching
    url_pattern = r'http[s]?://(?:[a-zA-Z]|[0-9]|[$-_@.&+]|[!*\\(\\),]|(?:%[0-9a-fA-F][0-9a-fA-F]))+'
    urls = re.findall(url_pattern, user_msg)
    
    if not urls:
        return ''
    
    # Process the first URL found
    url = urls[0]
    
    try:
        # Check if it's a YouTube URL
        url_domain = urlparse(url).netloc
        if url_domain == 'www.youtube.com':
            return get_youtube_transcript(url)
        
        # Add headers to mimic a browser request
        headers = {
            'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
        }
        
        response = requests.get(url, headers=headers, timeout=10)
        response.raise_for_status()
        
        # Parse HTML content
        soup = BeautifulSoup(response.text, 'html.parser')
        
        # Remove script and style elements
        for script in soup(["script", "style"]):
            script.decompose()
        
        # Extract text content
        text = soup.get_text()
        
        # Clean up text
        lines = (line.strip() for line in text.splitlines())
        chunks = (phrase.strip() for line in lines for phrase in line.split("  "))
        text = ' '.join(chunk for chunk in chunks if chunk)
        
        return text
        
    except Exception as e:
        print(f"Error fetching URL content: {str(e)}")
        return f"Error fetching content from URL: {str(e)}"
```

---

## 🔧 Environment Configuration

### **.env File**

```env
# AWS Configuration
VITE_AWS_REGION=us-east-1

# Cognito Configuration
VITE_USER_POOL_ID=us-east-1_PcdOWkbpi
VITE_USER_POOL_CLIENT_ID=6jltih2utsc460jtrf2oha8ta

# API Gateway Configuration
VITE_API_GATEWAY_ENDPOINT=https://0dm3fce1s0.execute-api.us-east-1.amazonaws.com/dev/genai
```

---

### **vite.config.js**

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      './runtimeConfig': './runtimeConfig.browser',
    }
  },
  server: {
    port: 8082,  // Development server port
  },
  define: {
    global: {},
    'process.env': {}
  }
})
```

---

## 📦 Package Configuration

### **package.json - Key Dependencies**

```json
{
  "name": "guidance-for-generative-ai-assistant-on-aws",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "aws-amplify": "^6.12.1",
    "@aws-amplify/ui-react": "^6.9.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "html-react-parser": "^5.2.2",
    "react-pdftotext": "^1.3.4"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.4",
    "vite": "^6.0.5"
  }
}
```

---

### **requirements.txt - Lambda Dependencies**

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

## 🚀 Deployment Commands

### **Build Lambda Layer with Docker**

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

# Attach layer to Lambda function
aws lambda update-function-configuration \
  --function-name GenAI-Assistant-GenAI-Assistant-Stack \
  --layers arn:aws:lambda:us-east-1:ACCOUNT_ID:layer:genai-assistant-layer:3
```

---

### **Deploy CloudFormation Stack**

```bash
# Deploy stack
aws cloudformation create-stack \
  --stack-name GenAI-Assistant-Stack \
  --template-body file://src/assets/guidance-for-genai-assistant.yaml \
  --parameters \
    ParameterKey=HostingOption,ParameterValue=local \
    ParameterKey=TokenGithubOauth,ParameterValue=dummy \
    ParameterKey=RepositoryUrlGithub,ParameterValue=https://github.com/fotso94/guidance-for-generative-ai-assistant-on-aws \
  --capabilities CAPABILITY_NAMED_IAM

# Wait for completion
aws cloudformation wait stack-create-complete \
  --stack-name GenAI-Assistant-Stack

# Get stack outputs
aws cloudformation describe-stacks \
  --stack-name GenAI-Assistant-Stack \
  --query 'Stacks[0].Outputs'
```

---

### **Start Frontend Development Server**

```bash
# Install dependencies
npm ci

# Start Vite dev server
npm run dev

# Open browser
open http://localhost:8082/
```

---

## 📊 Monitoring Commands

### **View Lambda Logs**

```bash
# Real-time logs
aws logs tail /aws/lambda/GenAI-Assistant-GenAI-Assistant-Stack --follow

# Last 1 hour
aws logs tail /aws/lambda/GenAI-Assistant-GenAI-Assistant-Stack --since 1h

# Filter for errors
aws logs tail /aws/lambda/GenAI-Assistant-GenAI-Assistant-Stack --filter-pattern "ERROR"
```

---

### **Check DynamoDB Items**

```bash
# Get item count
aws dynamodb describe-table \
  --table-name GenAI-Table-GenAI-Assistant-Stack \
  --query 'Table.ItemCount'

# Scan table (first 10 items)
aws dynamodb scan \
  --table-name GenAI-Table-GenAI-Assistant-Stack \
  --max-items 10
```

---

## 🔍 Debugging Tips

### **Frontend Debugging**

```javascript
// Enable verbose logging
console.log('API Endpoint:', import.meta.env.VITE_API_GATEWAY_ENDPOINT);
console.log('User Pool ID:', import.meta.env.VITE_USER_POOL_ID);
console.log('Request payload:', JSON.stringify(payload, null, 2));

// Check network requests in browser DevTools
// Network tab → Filter by "genai" → View request/response
```

---

### **Lambda Debugging**

```python
# Add detailed logging
print(f"Event: {json.dumps(event, indent=2)}")
print(f"User ID: {user_id}")
print(f"Chat ID: {chat_id}")
print(f"Model ID: {model_id}")
print(f"User message: {user_msg}")
print(f"Response: {response_text}")

# Check CloudWatch Logs
# AWS Console → CloudWatch → Log Groups → /aws/lambda/GenAI-Assistant-GenAI-Assistant-Stack
```

---

**Document Version:** 1.0  
**Last Updated:** October 1, 2025

