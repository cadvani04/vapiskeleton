# Vapi Voice Assistant State Monitor

A real-time monitoring system that tracks when users are speaking vs listening during Vapi voice assistant calls. Perfect for triggering external APIs or automations based on conversation state.

## Setup

1. **Clone and install:**
   ```bash
   git clone <this-repo>
   cd vapiskeleton
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install fastapi uvicorn requests python-dotenv pydantic daily-python
   ```

2. **Set up environment variables:**
   ```bash
   echo "VAPI_API_KEY=your_vapi_api_key_here" > .env
   ```

3. **Get your Vapi credentials:**
   - Go to [Vapi Dashboard](https://dashboard.vapi.ai)
   - Copy your API key and Assistant ID
   - Update the assistant ID in `backend/vapi_monitor.py` (line 112)

## Usage

### Basic Monitoring

1. **Start the web interface:**
   ```bash
   cd backend
   python3 server.py
   ```
   Open `http://localhost:8002` to see the state display.

2. **Start Vapi call monitoring:**
   ```bash
   # In a new terminal (same venv)
   cd backend
   python3 vapi_monitor.py
   ```
   This creates a Vapi web call and monitors speaking/listening states.

### Hooking Up External APIs

The system sends HTTP POST requests to `http://localhost:8002/user_state` with this payload:
```json
{"state": "speaking"}  // or "listening"
```

**To integrate with your own API:**

1. **Modify the API endpoint** in `backend/vapi_monitor.py`:
   ```python
   self.local_server = "https://your-api.com"  # Change this line
   ```

2. **Or add webhook forwarding** in `backend/server.py`:
   ```python
   @app.post("/user_state")
   async def update_user_state(user_state: UserState):
       global current_state
       current_state["state"] = user_state.state
       
       # Forward to your external API
       try:
           requests.post("https://your-api.com/webhook", 
                        json={"vapi_state": user_state.state})
       except:
           pass  # Handle errors
       
       return {"status": "success"}
   ```

3. **Or use the state data directly** by polling `http://localhost:8002/current_state`

### Integration Examples

**Trigger Slack notifications:**
```python
if user_state.state == "speaking":
    slack_webhook("User is speaking to the AI assistant")
```

**Control smart home devices:**
```python
if user_state.state == "listening":
    turn_on_indicator_light()  # Show AI is listening
else:
    turn_off_indicator_light()  # User is talking
```

**Log conversation analytics:**
```python
analytics.track("conversation_state", {
    "state": user_state.state,
    "timestamp": datetime.now(),
    "call_id": call_id
})
```

## Testing

**Test the frontend without Vapi:**
```bash
python3 test_states.py  # Simulates state changes
```

**Test your assistant configuration:**
```bash
python3 test_assistant.py  # Verifies assistant ID is valid
```

## How It Works

1. **Vapi Integration**: Creates web calls via Vapi's REST API
2. **State Detection**: Monitors call status and simulates speaking/listening states
3. **Real-time Updates**: Sends HTTP requests when states change
4. **Web Interface**: Shows current state visually
5. **API Integration**: Easy to hook into external services

## Files

- `backend/server.py` - FastAPI server with web interface and webhook endpoints
- `backend/vapi_monitor.py` - Main Vapi integration and state monitoring
- `backend/test_states.py` - Test state changes without Vapi
- `backend/test_assistant.py` - Validate Vapi assistant configuration

## Troubleshooting

- **"Call ends immediately"**: Check your assistant ID and Vapi dashboard configuration
- **"No state updates"**: Ensure `server.py` is running on port 8002
- **"Assistant not found"**: Verify your API key and assistant ID are correct

## API Reference

**POST /user_state**
```json
{"state": "speaking|listening"}
```

**GET /current_state**
```json
{
  "state": "listening",
  "last_updated": "now"
}
``` 