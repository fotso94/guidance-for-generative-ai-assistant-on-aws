# 🐛 Bug Fix: YouTube Transcript API Error

## Issue Summary

**Error:** `type object 'YouTubeTranscriptApi' has no attribute 'get_transcript'`  
**Frequency:** 5 occurrences during testing  
**Impact:** HIGH - YouTube transcript feature completely non-functional  
**Priority:** 🔴 CRITICAL

---

## Root Cause Analysis

### **Current Code (Line 146 in CloudFormation template):**
```python
from youtube_transcript_api import YouTubeTranscriptApi

def get_youtube_transcript(url):
    video_id = extract_youtube_video_id(url)
    if video_id:
        transcript_list = YouTubeTranscriptApi.get_transcript(video_id)  # ❌ FAILS
        full_transcript = ""
        for entry in transcript_list:
            full_transcript += f"{entry['text']} "
        
        transcript = full_transcript.strip()
        return transcript
    return ''
```

### **The Problem:**

The error message `type object 'YouTubeTranscriptApi' has no attribute 'get_transcript'` suggests one of two issues:

1. **Import Issue:** The `youtube_transcript_api` package might not be properly installed in the Lambda layer
2. **API Change:** The YouTube Transcript API might have changed its interface
3. **Exception Handling:** The code lacks proper error handling for common YouTube API errors

### **Evidence from Logs:**
```
User message: "https://www.youtube.com/watch?v=BTivsHlVcGU&list=RDBTivsHlVcGU&start_radio=1  
Error fetching content from URL: type object 'YouTubeTranscriptApi' has no attribute 'get_transcript'"
```

---

## Solution

### **Option 1: Fix Import and Add Error Handling (RECOMMENDED)**

```python
from youtube_transcript_api import YouTubeTranscriptApi
from youtube_transcript_api._errors import TranscriptsDisabled, NoTranscriptFound, VideoUnavailable

def get_youtube_transcript(url):
    """
    Extract transcript from YouTube video URL.
    
    Args:
        url (str): YouTube video URL
        
    Returns:
        str: Video transcript or error message
    """
    try:
        video_id = extract_youtube_video_id(url)
        if not video_id:
            return "Error: Could not extract video ID from URL"
        
        # Get transcript (try multiple languages)
        try:
            # Try English first
            transcript_list = YouTubeTranscriptApi.get_transcript(video_id, languages=['en'])
        except:
            # Try any available language
            transcript_list = YouTubeTranscriptApi.get_transcript(video_id)
        
        # Combine transcript entries
        full_transcript = " ".join([entry['text'] for entry in transcript_list])
        
        return full_transcript.strip()
        
    except TranscriptsDisabled:
        return "Error: Transcripts are disabled for this video"
    except NoTranscriptFound:
        return "Error: No transcript available for this video"
    except VideoUnavailable:
        return "Error: Video is unavailable or private"
    except Exception as e:
        return f"Error fetching YouTube transcript: {str(e)}"
```

### **Option 2: Use Alternative API Method**

```python
from youtube_transcript_api import YouTubeTranscriptApi

def get_youtube_transcript(url):
    """
    Extract transcript from YouTube video URL using list_transcripts method.
    
    Args:
        url (str): YouTube video URL
        
    Returns:
        str: Video transcript or error message
    """
    try:
        video_id = extract_youtube_video_id(url)
        if not video_id:
            return "Error: Could not extract video ID from URL"
        
        # List all available transcripts
        transcript_list = YouTubeTranscriptApi.list_transcripts(video_id)
        
        # Try to get English transcript first
        try:
            transcript = transcript_list.find_transcript(['en'])
        except:
            # Get any available transcript
            transcript = transcript_list.find_generated_transcript(['en', 'es', 'fr', 'de'])
        
        # Fetch the transcript data
        transcript_data = transcript.fetch()
        
        # Combine transcript entries
        full_transcript = " ".join([entry['text'] for entry in transcript_data])
        
        return full_transcript.strip()
        
    except Exception as e:
        return f"Error fetching YouTube transcript: {str(e)}"
```

### **Option 3: Verify Package Installation**

The issue might be that `youtube-transcript-api` is not properly installed in the Lambda layer. Let's verify:

**Check requirements.txt:**
```bash
cat src/assets/requirements.txt | grep youtube
```

**Expected output:**
```
youtube-transcript-api
```

If missing, add it to `requirements.txt`:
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
youtube-transcript-api  # ← ADD THIS LINE
```

Then rebuild the Lambda layer:
```bash
cd src/assets
docker run --rm --platform linux/amd64 \
  -v "$PWD":/var/task \
  --entrypoint /bin/bash \
  public.ecr.aws/lambda/python:3.9 \
  -c "pip install -r requirements.txt -t python/"
zip -r genai-assistant-layer.zip python/
```

---

## Implementation Steps

### **Step 1: Update requirements.txt (if needed)**
```bash
cd src/assets
echo "youtube-transcript-api" >> requirements.txt
```

### **Step 2: Update Lambda Function Code**

Edit `src/assets/guidance-for-genai-assistant.yaml` and replace the `get_youtube_transcript` function (around line 143-151) with the improved version from Option 1.

### **Step 3: Rebuild Lambda Layer**
```bash
cd src/assets
docker run --rm --platform linux/amd64 \
  -v "$PWD":/var/task \
  --entrypoint /bin/bash \
  public.ecr.aws/lambda/python:3.9 \
  -c "pip install -r requirements.txt -t python/"
zip -r genai-assistant-layer.zip python/
```

### **Step 4: Upload New Layer**
```bash
BUCKET_NAME=$(cat /tmp/bucket-name.txt)
aws s3 cp genai-assistant-layer.zip s3://$BUCKET_NAME/

LAYER_ARN=$(aws lambda publish-layer-version \
  --layer-name genai-assistant-layer \
  --content S3Bucket=$BUCKET_NAME,S3Key=genai-assistant-layer.zip \
  --compatible-runtimes python3.9 \
  --query 'LayerVersionArn' \
  --output text)

echo "New Layer ARN: $LAYER_ARN"
```

### **Step 5: Update CloudFormation Stack**
```bash
aws cloudformation update-stack \
  --stack-name GenAI-Assistant-Stack \
  --template-body file://src/assets/guidance-for-genai-assistant.yaml \
  --capabilities CAPABILITY_IAM

# Wait for update to complete
aws cloudformation wait stack-update-complete \
  --stack-name GenAI-Assistant-Stack
```

### **Step 6: Test the Fix**
```bash
aws lambda invoke \
  --function-name GenAI-Assistant-GenAI-Assistant-Stack \
  --payload '{"body": "{\"user_msg\": \"https://www.youtube.com/watch?v=dQw4w9WgXcQ\", \"user_id\": \"test-user\", \"chat_id\": \"test-session\", \"user_model\": \"nova-pro\"}"}' \
  /tmp/youtube-test.json

cat /tmp/youtube-test.json | python3 -m json.tool
```

---

## Testing Checklist

After implementing the fix, test the following scenarios:

- [ ] YouTube video with English transcript
- [ ] YouTube video with non-English transcript
- [ ] YouTube video with auto-generated captions
- [ ] YouTube video with no transcript available
- [ ] YouTube video that is private/unavailable
- [ ] Invalid YouTube URL
- [ ] YouTube playlist URL
- [ ] YouTube short URL (youtu.be)

---

## Expected Behavior After Fix

### **Scenario 1: Video with Transcript**
```
User: "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
Bot: [Displays transcript content with proper formatting]
```

### **Scenario 2: Video without Transcript**
```
User: "https://www.youtube.com/watch?v=XXXXX"
Bot: "Error: No transcript available for this video"
```

### **Scenario 3: Invalid URL**
```
User: "https://www.youtube.com/invalid"
Bot: "Error: Could not extract video ID from URL"
```

---

## Alternative: Fallback to Video Metadata

If transcripts are frequently unavailable, consider adding a fallback to fetch video metadata:

```python
def get_youtube_info(url):
    """
    Get YouTube video information (title, description, etc.)
    """
    try:
        video_id = extract_youtube_video_id(url)
        if not video_id:
            return "Error: Could not extract video ID from URL"
        
        # Try to get transcript first
        try:
            transcript = get_youtube_transcript(url)
            if not transcript.startswith("Error"):
                return f"Video Transcript:\n\n{transcript}"
        except:
            pass
        
        # Fallback to video metadata using YouTube Data API or web scraping
        response = requests.get(f"https://www.youtube.com/watch?v={video_id}")
        soup = BeautifulSoup(response.text, 'html.parser')
        
        # Extract title and description from page
        title = soup.find('meta', property='og:title')
        description = soup.find('meta', property='og:description')
        
        result = f"Video Title: {title['content'] if title else 'N/A'}\n\n"
        result += f"Description: {description['content'] if description else 'N/A'}\n\n"
        result += "Note: Transcript not available for this video."
        
        return result
        
    except Exception as e:
        return f"Error fetching YouTube information: {str(e)}"
```

---

## Monitoring and Validation

After deploying the fix, monitor CloudWatch logs for:

1. **Success Rate:** Percentage of successful YouTube transcript extractions
2. **Error Types:** Distribution of error messages (no transcript, disabled, etc.)
3. **Performance:** Time taken to fetch transcripts
4. **Usage:** Number of YouTube URL requests

**CloudWatch Insights Query:**
```
fields @timestamp, @message
| filter @message like /youtube/
| filter @message like /Error/
| stats count() by @message
```

---

## Conclusion

The YouTube transcript feature bug is caused by either:
1. Missing `youtube-transcript-api` package in Lambda layer
2. Lack of proper error handling for common API exceptions

**Recommended Action:** Implement Option 1 (improved error handling) and verify package installation.

**Estimated Fix Time:** 30 minutes  
**Testing Time:** 15 minutes  
**Total Time:** 45 minutes

---

**Status:** 🔴 PENDING FIX  
**Priority:** HIGH  
**Assigned To:** Development Team  
**Due Date:** Immediate

