# CLAUDE.md - AI Assistant Guide for SmolVLM Real-time Webcam

## Project Overview

**SmolVLM Real-time Webcam** is a single-page web application that demonstrates real-time vision AI by capturing webcam frames and sending them to a local llama.cpp server running SmolVLM-500M-Instruct model for analysis.

### Key Characteristics
- **Type**: Pure frontend web application (vanilla HTML/CSS/JavaScript)
- **Build System**: None (zero dependencies, runs directly in browser)
- **Architecture**: Single-file application with embedded styles and scripts
- **Purpose**: Educational demo for real-time vision AI using llama.cpp

## Repository Structure

```
smolvlm-realtime-webcam/
├── index.html       # Main application (all code in one file)
├── README.md        # User-facing documentation
├── demo.png         # Screenshot demonstration
├── LICENSE          # Public domain license
└── CLAUDE.md        # This file (AI assistant guide)
```

### File Descriptions

#### index.html (lines 1-265)
The entire application in a single HTML file containing:
- **HTML Structure** (lines 1-71): Page layout, video element, canvas, controls
- **CSS Styles** (lines 7-70): Embedded styling for UI components
- **JavaScript Logic** (lines 106-263): Application logic including:
  - Camera initialization (lines 149-159)
  - Frame capture (lines 161-171)
  - API communication (lines 122-146)
  - UI state management (lines 200-248)

**Key Components:**
- `#videoFeed` - Displays live webcam stream
- `#canvas` - Hidden canvas for frame capture
- `#instructionText` - User prompt/instruction to the AI
- `#responseText` - AI model response display
- `#intervalSelect` - Request frequency control (100ms-2s)
- `#baseURL` - llama.cpp server endpoint configuration

## Development Workflows

### Making Changes

Since this is a single-file application with no build process:

1. **Edit directly**: Modify `index.html` directly
2. **Test locally**: Open `index.html` in a browser (requires HTTPS or localhost for camera access)
3. **No compilation needed**: Changes are immediately visible on page refresh

### Testing Requirements

**Prerequisites for testing:**
- llama.cpp server running locally on port 8080
- Camera/webcam access (HTTPS or localhost required)
- Modern browser with WebRTC support

**To test changes:**
```bash
# 1. Start llama.cpp server (separate terminal)
llama-server -hf ggml-org/SmolVLM-500M-Instruct-GGUF -ngl 99

# 2. Open index.html in browser
# - Use file:// protocol (may have camera restrictions)
# - OR use local server: python3 -m http.server 8000
```

### Git Workflow

**Current branch**: `claude/claude-md-mjm1xip0t0oxemle-Ud9ct`

**Standard workflow:**
1. Make changes to files
2. Commit with descriptive messages
3. Push to current claude branch: `git push -u origin <branch-name>`
4. Branch names must start with 'claude/' and match session ID

**Retry logic for network operations:**
- If push/fetch fails, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

## Code Conventions and Patterns

### JavaScript Patterns

1. **Vanilla JavaScript**: No frameworks or libraries
   - Use native DOM APIs (`document.getElementById`, etc.)
   - Use native Fetch API for HTTP requests
   - Use native async/await for asynchronous operations

2. **State Management**: Simple global variables
   - `stream` - MediaStream from camera
   - `intervalId` - Timer for periodic requests
   - `isProcessing` - Boolean flag for processing state

3. **Async Patterns**:
   - Camera initialization: `async/await` with try/catch
   - API requests: `async/await` with error handling
   - Use `.catch()` for promise error handling

4. **Naming Conventions**:
   - camelCase for variables and functions
   - Element IDs use camelCase with descriptive names
   - Functions prefixed by action: `handleStart`, `sendData`, `captureImage`

### CSS Organization

- **Embedded styles**: All CSS in `<style>` tag (lines 7-70)
- **BEM-like naming**: Descriptive class names (`.controls`, `.io-areas`)
- **Utility classes**: `.hidden` for visibility control
- **State classes**: `.start`, `.stop` for button states

### HTML Structure

- Semantic HTML5 elements
- Accessible form controls with labels
- Video element with `autoplay playsinline` for mobile compatibility
- Hidden canvas for frame capture without visual display

## API Integration

### llama.cpp Server Communication

**Endpoint**: `POST /v1/chat/completions`

**Request format** (lines 128-138):
```javascript
{
  max_tokens: 100,
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: instruction },
        { type: 'image_url', image_url: { url: imageBase64URL } }
      ]
    }
  ]
}
```

**Response handling** (lines 144-145):
- Extract: `data.choices[0].message.content`
- Display errors with status codes
- Graceful error messages to user

### Image Capture Details

- Format: JPEG (data URL)
- Quality: 0.8 (80% compression)
- Resolution: Native video resolution (typically 640x480 or higher)
- Encoding: Base64 data URL (lines 170)

## Common Modification Scenarios

### 1. Changing Default Settings

**Instruction prompt** (line 115):
```javascript
instructionText.value = "What do you see?";
```

**Default interval** (line 99):
```html
<option value="500" selected>500ms</option>
```

**Server URL** (line 82):
```html
<input id="baseURL" name="Instruction" value="http://localhost:8080">
```

### 2. Adjusting API Parameters

**Max tokens** (line 129):
```javascript
max_tokens: 100,  // Increase for longer responses
```

**Image quality** (line 170):
```javascript
return canvas.toDataURL('image/jpeg', 0.8);  // 0.0-1.0
```

### 3. Modifying UI Layout

**Video dimensions** (lines 38-44):
```css
#videoFeed {
    width: 480px;
    height: 360px;
    /* ... */
}
```

### 4. Adding New Interval Options

Add to select element (lines 96-102):
```html
<option value="3000">3s</option>
```

## Error Handling Patterns

### Camera Access Errors (lines 154-158)
- Catch MediaDevices errors
- Display user-friendly messages
- Guide users on permission/HTTPS requirements

### API Request Errors (lines 140-143, 194-197)
- Check HTTP response status
- Parse error messages
- Display in `responseText` field
- Console logging for debugging

### Stream Validation (lines 162-164)
- Check stream exists before capture
- Validate video dimensions
- Return null on failure

## Browser Compatibility

### Requirements
- WebRTC support (getUserMedia API)
- Canvas API
- Fetch API
- ES6+ JavaScript (async/await, const/let, arrow functions)

### Security Requirements
- **HTTPS or localhost**: Required for camera access
- **User permissions**: Must grant camera access
- **CORS**: Server must accept requests from page origin

## Performance Considerations

### Optimization Points

1. **Image Quality** (line 170): Balance quality vs payload size
   - Lower quality = faster transmission, less accurate analysis
   - Current: 0.8 (80%) is a good balance

2. **Request Interval** (lines 96-102): Balance latency vs server load
   - Faster intervals = more real-time, higher server load
   - Default 500ms is reasonable for demo

3. **Max Tokens** (line 129): Limit response length
   - Fewer tokens = faster inference
   - 100 tokens suitable for brief descriptions

4. **Overlap Prevention** (line 174): Prevents request queuing
   - Skips new requests if previous still processing
   - Maintains consistent interval

## Security Notes

### Public Domain License
All code is public domain - no attribution required, use freely.

### Data Privacy
- All processing happens locally (user's browser → local server)
- No data sent to external services (default configuration)
- Camera stream never leaves user's machine
- Base64 images sent only to configured server URL

### Input Validation
- Minimal validation (educational demo, not production)
- Server URL configurable (users responsible for endpoint security)
- No authentication implemented

## Extending the Application

### Common Extension Ideas

1. **Save/Load Instructions**: Add presets for common queries
2. **Response History**: Store previous responses
3. **Multiple Models**: Add model selection dropdown
4. **Screenshot Capture**: Save interesting frames
5. **JSON Mode**: Parse structured responses
6. **Performance Metrics**: Display inference time

### Adding Features - Best Practices

When extending this application:

1. **Maintain simplicity**: Keep single-file architecture if possible
2. **Progressive enhancement**: Don't break core functionality
3. **Preserve vanilla JS**: Avoid introducing dependencies unless necessary
4. **Update README**: Document new features for users
5. **Test camera access**: Ensure changes don't break WebRTC

### Example: Adding Response History

```javascript
// Add after line 119
let responseHistory = [];

// Modify in sendData function after line 193
const response = await sendChatCompletionRequest(payload.instruction, payload.imageBase64URL);
responseHistory.push({ timestamp: Date.now(), response });
responseText.value = response;
```

## Debugging Tips

### Common Issues

1. **Camera not working**:
   - Check HTTPS/localhost requirement
   - Verify browser permissions
   - Check console for getUserMedia errors

2. **Server connection fails**:
   - Verify llama-server is running on port 8080
   - Check server logs for errors
   - Verify CORS configuration if needed

3. **Slow responses**:
   - Check server GPU utilization
   - Reduce image quality (line 170)
   - Increase interval between requests
   - Reduce max_tokens (line 129)

### Browser Console Debugging

Key console.log points:
- Line 155: Camera access errors
- Line 163: Image capture warnings
- Line 195: API request errors

Add debugging:
```javascript
console.log('Captured image size:', imageBase64URL.length);
console.log('Sending instruction:', instruction);
console.log('Response received:', response);
```

## AI Assistant Guidelines

### When Modifying Code

1. **Read first**: Always read `index.html` before making changes
2. **Preserve structure**: Keep embedded CSS/JS unless extracting is requested
3. **Test implications**: Consider camera access when modifying code
4. **Maintain simplicity**: This is a demo - avoid over-engineering
5. **No dependencies**: Don't add npm packages, frameworks, or build tools unless explicitly requested

### Common User Requests

**"Make it work with different models"**:
- Update README with model instructions
- Consider adding model selection UI
- Test with llama.cpp multimodal models

**"Add error handling"**:
- Already has basic error handling
- Can enhance with retry logic, better messages
- Don't break existing functionality

**"Improve performance"**:
- Suggest interval adjustments
- Image quality reduction
- Max tokens optimization
- Consider batch processing caveats

**"Make it production-ready"**:
- This is a demo - clarify production requirements
- Consider: authentication, error recovery, monitoring, testing
- May require architecture change (separate files, build process)

### Code Style to Maintain

- 4-space indentation (existing style in index.html)
- Single quotes for JavaScript strings (existing style)
- Descriptive variable names (existing: `instructionText`, not `txt`)
- Comments for complex logic (existing: lines 121, 148, etc.)
- Async/await over promise chains

### Commit Message Style

Based on git history (single "init" commit):
- Concise, descriptive messages
- Use imperative mood: "Add feature" not "Added feature"
- Examples:
  - "Add JSON response parsing"
  - "Improve error handling for camera access"
  - "Update llama.cpp server configuration"

## Resources and References

### Project Dependencies (External)
- **llama.cpp**: https://github.com/ggml-org/llama.cpp
- **SmolVLM Model**: https://huggingface.co/ggml-org/SmolVLM-500M-Instruct-GGUF
- **Multimodal Models**: https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md

### Web APIs Used
- **MediaDevices.getUserMedia()**: Camera access
- **Canvas API**: Frame capture and encoding
- **Fetch API**: HTTP requests
- **Interval timers**: setInterval/clearInterval

### Browser Documentation
- MDN WebRTC: https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API
- MDN Canvas: https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API
- MDN Fetch: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API

## Quick Reference

### Key Files
- `index.html` - Entire application (265 lines)

### Key Functions
- `initCamera()` (line 149) - Initialize webcam access
- `captureImage()` (line 161) - Capture frame from video
- `sendChatCompletionRequest()` (line 122) - Send to llama.cpp server
- `sendData()` (line 173) - Main processing loop
- `handleStart()` (line 200) - Start processing
- `handleStop()` (line 225) - Stop processing

### Configuration Points
- Line 82: Server URL
- Line 115: Default instruction
- Line 129: Max tokens
- Line 170: Image quality
- Lines 96-102: Interval options

### Testing Checklist
- [ ] llama-server running on port 8080
- [ ] HTTPS or localhost environment
- [ ] Camera permissions granted
- [ ] Browser supports WebRTC
- [ ] Server model loaded correctly

---

*This guide was created to help AI assistants understand and work effectively with the SmolVLM Real-time Webcam project. Last updated: 2025-12-25*
