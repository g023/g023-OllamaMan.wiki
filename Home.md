# OllamaMan Wiki

Welcome to the OllamaMan Wiki! This comprehensive documentation will guide you through setup, usage, features, and development of the Ollama Manager application.

## Table of Contents

- [Home](#home)
- [Getting Started](#getting-started)
- [Features](#features)
- [Installation](#installation)
- [Configuration](#configuration)
- [User Guide](#user-guide)
- [API Reference](#api-reference)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [FAQ](#faq)

---

## Home

**OllamaMan** is a web-based management and interaction platform for Ollama servers. It provides a user-friendly graphical interface to manage AI models, run inference, and interact with large language models running locally or on remote machines without using the command line.

### Quick Links
- **GitHub Repository**: [g023/g023-OllamaMan](https://github.com/g023/g023-OllamaMan)
- **Ollama Official Website**: [ollama.com](https://ollama.com)
- **Issues & Discussions**: [GitHub Issues](https://github.com/g023/g023-OllamaMan/issues)

---

## Getting Started

### What is Ollama?

**Ollama** is an open-source platform that enables running large language models (LLMs) locally on your hardware without cloud dependencies. It provides:

- **Privacy**: All data stays on your local machine
- **Control**: Full management of your AI models
- **Flexibility**: Support for various model architectures
- **Performance**: Optimized for local hardware

Ollama handles the complexity of LLM deployment by packaging models with their dependencies and providing a simple REST API for programmatic access.

### What is OllamaMan?

OllamaMan is a comprehensive web-based interface that sits on top of Ollama's REST API, making model management and interaction accessible to users who prefer graphical interfaces over command-line tools.

#### Key Advantages Over CLI:
- **No terminal knowledge required** - Intuitive web interface
- **Real-time monitoring** - Visual server status and performance metrics
- **Multi-server management** - Connect to multiple Ollama instances
- **Advanced features** - Model creation, customization, and advanced interactions
- **Accessibility** - Works on any device with a web browser

---

## Features

### 🎯 Core Features

#### 1. **Model Management**
- Browse available models from the Ollama library
- Download and install models with one click
- Organize and categorize your local models
- View detailed model information (size, parameters, tags)
- Delete and unload unused models
- Manage multiple model versions

#### 2. **Interactive Chat**
- Conversational interface with your AI models
- Multi-turn conversations with context awareness
- Advanced conversation controls and settings
- Save and load conversation history
- Export conversations in various formats

#### 3. **Text Generation**
- Single-prompt text completion
- Batch text generation
- Customizable generation parameters
  - Temperature (creativity level)
  - Top-P (diversity control)
  - Top-K (token filtering)
  - Max tokens (output length)

#### 4. **Embeddings Generation**
- Generate vector representations of text
- Embedding visualization and analysis
- Batch embedding processing
- Useful for semantic search and similarity analysis

#### 5. **Model Customization**
- Create custom models using Modelfiles
- Fine-tune model parameters
- Define system prompts and behaviors
- Import custom models from local sources
- Export and share custom models

#### 6. **Server Monitoring**
- Real-time server status dashboard
- Performance metrics and statistics
- Memory usage tracking
- Model loading/unloading status
- Connection health monitoring

#### 7. **Multi-Server Support**
- Connect to multiple Ollama servers
- Remote server management
- Server switching interface
- Connection profiles and presets

---

## Installation

### System Requirements

#### Minimum Requirements:
- **OS**: Windows, macOS, or Linux
- **RAM**: 4GB minimum (8GB+ recommended)
- **Disk Space**: 10GB+ for models
- **Browser**: Modern web browser (Chrome, Firefox, Safari, Edge)

#### Recommended Specifications:
- **RAM**: 16GB or more
- **GPU**: NVIDIA CUDA or AMD ROCm capable GPU (optional but recommended)
- **Storage**: SSD with 100GB+ capacity for multiple models

### Prerequisites

1. **Install Ollama**
   - Visit [ollama.com](https://ollama.com)
   - Download and install for your operating system
   - Start the Ollama service

   ```bash
   # Verify Ollama installation
   ollama --version
   
   # Start Ollama service
   ollama serve
   ```

2. **Install Node.js** (if running OllamaMan locally)
   - Download from [nodejs.org](https://nodejs.org)
   - Version 14 or higher required

### Installation Steps

#### Option 1: Run OllamaMan Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/g023/g023-OllamaMan.git
   cd g023-OllamaMan
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Access the application**
   - Open your browser
   - Navigate to `http://localhost:3000` (or the port specified)

#### Option 2: Docker Deployment

1. **Build the Docker image**
   ```bash
   docker build -t ollamaman .
   ```

2. **Run the container**
   ```bash
   docker run -p 3000:3000 \
     -e OLLAMA_HOST=http://localhost:11434 \
     ollamaman
   ```

3. **Access the application**
   - Navigate to `http://localhost:3000`

#### Option 3: Production Deployment

See the [Production Deployment Guide](#production-deployment) for enterprise setups.

---

## Configuration

### Connection Settings

#### Local Ollama Server

By default, OllamaMan connects to Ollama running on `localhost:11434`.

```javascript
// Default configuration
const OLLAMA_HOST = 'http://localhost:11434'
```

#### Remote Ollama Server

To connect to a remote Ollama instance:

1. Open Settings in OllamaMan
2. Navigate to "Server Configuration"
3. Enter the remote server URL
   ```
   http://<remote-ip>:11434
   ```
4. Click "Test Connection"
5. Save configuration

**Important**: Ensure your remote Ollama server is accessible and has CORS enabled if required.

### Environment Variables

Create a `.env` file in the root directory:

```env
# OllamaMan Configuration
REACT_APP_OLLAMA_HOST=http://localhost:11434
REACT_APP_API_TIMEOUT=30000
REACT_APP_ENABLE_DEBUG=false
REACT_APP_MAX_CHAT_HISTORY=1000

# Server Configuration
PORT=3000
NODE_ENV=production
```

### Advanced Settings

#### API Timeout Configuration
- Default: 30 seconds
- Adjustable in Settings > Advanced
- Important for large model operations

#### Chat History Management
- Auto-save conversations
- Configurable history limit
- Export format options

#### Performance Tuning
- Model loading preferences
- Memory management settings
- GPU utilization options

---

## User Guide

### Getting Started with OllamaMan

#### First Launch

1. **Verify Ollama Connection**
   - Check the server status indicator (green = connected)
   - If offline, ensure Ollama service is running

2. **Pull Your First Model**
   - Navigate to "Models" > "Browse"
   - Search for a model (e.g., "llama2", "mistral")
   - Click "Download" to pull the model
   - Wait for completion (size varies by model)

3. **Start a Chat Session**
   - Go to "Chat"
   - Select your downloaded model from the dropdown
   - Type your first message
   - Press Enter or click Send

### Detailed Workflows

#### Workflow 1: Chat with a Model

1. Navigate to the Chat tab
2. Select a model from the dropdown menu
3. Choose a preset or customize:
   - Temperature (0.0-1.0)
   - Top-P (0.0-1.0)
   - Top-K (integer)
4. Type your message in the input field
5. Press Enter or click Send
6. View the streamed response in real-time
7. Continue the conversation naturally

#### Workflow 2: Create a Custom Model

1. Navigate to "Models" > "Create Custom"
2. Fill in the model details:
   - **Model Name**: Unique identifier
   - **Base Model**: Choose foundation model
   - **System Prompt**: Define model behavior
   - **Parameters**: Adjust temperature, etc.
3. Click "Create Model"
4. The new model appears in your model list
5. Use it like any other model

#### Workflow 3: Generate Embeddings

1. Go to "Embeddings" tab
2. Select an embedding model
3. Input text or upload a file
4. Click "Generate"
5. View embeddings in vector format or visualization
6. Export results for analysis

#### Workflow 4: Monitor Server Performance

1. Open the Dashboard
2. View real-time metrics:
   - Current model loaded
   - Memory usage
   - Request history
   - Connection status
3. Access detailed logs if needed

### Advanced Features

#### Batch Processing

Process multiple prompts efficiently:

1. Go to "Tools" > "Batch Processing"
2. Upload a CSV with prompts
3. Select model and parameters
4. Click "Process"
5. Download results when complete

#### Model Fine-tuning

Customize model behavior for specific tasks:

1. Navigate to "Models" > "Customize"
2. Select base model
3. Define system prompt with specific instructions
4. Adjust generation parameters
5. Test and save as new model variant

#### Conversation Export

Save conversations for reference or sharing:

1. Open active conversation
2. Click "Export"
3. Choose format (JSON, TXT, Markdown, PDF)
4. Download file

---

## API Reference

### REST API Endpoints

OllamaMan exposes its own API alongside Ollama's native API.

#### Base URL
```
http://localhost:3000/api
```

### Authentication

Most endpoints don't require authentication for local deployments. For remote deployments, authentication may be required. Check your specific setup.

### Endpoints

#### 1. Server Status

**GET** `/status`

Get the current connection status and server information.

```bash
curl http://localhost:3000/api/status
```

Response:
```json
{
  "connected": true,
  "ollama_host": "http://localhost:11434",
  "version": "0.1.0",
  "uptime": 3600
}
```

#### 2. List Models

**GET** `/models`

List all available and downloaded models.

```bash
curl http://localhost:3000/api/models
```

Response:
```json
{
  "models": [
    {
      "name": "llama2",
      "size": 3829081600,
      "digest": "sha256:abc123...",
      "details": {
        "format": "gguf",
        "family": "llama",
        "families": ["llama"],
        "parameter_size": "7B",
        "quantization_level": "Q4_0"
      }
    }
  ]
}
```

#### 3. Generate Text

**POST** `/generate`

Generate text using a specific model.

```bash
curl -X POST http://localhost:3000/api/generate \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama2",
    "prompt": "What is AI?",
    "stream": false,
    "temperature": 0.7
  }'
```

Response:
```json
{
  "response": "AI stands for Artificial Intelligence...",
  "model": "llama2",
  "created_at": "2024-01-15T10:30:00Z",
  "done": true
}
```

#### 4. Chat Completion

**POST** `/chat`

Multi-turn conversation with context.

```bash
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama2",
    "messages": [
      {
        "role": "user",
        "content": "Hello, what is machine learning?"
      }
    ],
    "temperature": 0.7
  }'
```

#### 5. Generate Embeddings

**POST** `/embeddings`

Create vector embeddings for text.

```bash
curl -X POST http://localhost:3000/api/embeddings \
  -H "Content-Type: application/json" \
  -d '{
    "model": "nomic-embed-text",
    "input": "The quick brown fox"
  }'
```

Response:
```json
{
  "embeddings": [[0.1, 0.2, 0.3, ...]],
  "model": "nomic-embed-text"
}
```

#### 6. Pull Model

**POST** `/pull`

Download a model from the Ollama library.

```bash
curl -X POST http://localhost:3000/api/pull \
  -H "Content-Type: application/json" \
  -d '{
    "name": "mistral"
  }'
```

#### 7. Delete Model

**DELETE** `/models/{name}`

Remove a downloaded model.

```bash
curl -X DELETE http://localhost:3000/api/models/llama2
```

### Query Parameters

#### Common Parameters

- `timeout`: Request timeout in milliseconds (default: 30000)
- `stream`: Boolean to enable streaming responses
- `temperature`: Float (0.0-1.0) for response creativity
- `top_p`: Float (0.0-1.0) for diversity control
- `top_k`: Integer for token filtering

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: Cannot Connect to Ollama

**Symptoms**: "Connection refused" or "Server unavailable" error

**Solutions**:
1. Verify Ollama is running
   ```bash
   ollama serve
   ```
2. Check Ollama port (default 11434)
   ```bash
   netstat -an | grep 11434  # macOS/Linux
   netstat -ano | findstr 11434  # Windows
   ```
3. Update connection URL in OllamaMan settings
4. For remote connections, ensure firewall allows port 11434

#### Issue 2: Out of Memory Errors

**Symptoms**: Models fail to load or crash after loading

**Solutions**:
1. Reduce model size (try smaller quantization)
2. Unload other models before loading new ones
3. Increase available RAM or enable swap
4. Check system requirements match model size

#### Issue 3: Slow Response Times

**Symptoms**: Long delays when generating text

**Solutions**:
1. Check CPU/GPU utilization
2. Close other applications consuming resources
3. Use smaller models for testing
4. Enable GPU acceleration if available
5. Check network latency for remote servers

#### Issue 4: Model Download Fails

**Symptoms**: Download stops or hangs

**Solutions**:
1. Check internet connection
2. Verify disk space availability
3. Try downloading again (resume feature available)
4. Check Ollama logs for detailed errors
   ```bash
   # View Ollama logs
   ollama logs
   ```

#### Issue 5: UI Not Loading

**Symptoms**: Blank page or white screen

**Solutions**:
1. Clear browser cache
   - Press `Ctrl+Shift+Delete` (or `Cmd+Shift+Delete` on Mac)
2. Try different browser
3. Check browser console for errors
   - Press `F12` to open Developer Tools
4. Ensure JavaScript is enabled
5. Restart OllamaMan service

### Debug Mode

Enable debug logging for troubleshooting:

1. Set environment variable:
   ```bash
   export REACT_APP_ENABLE_DEBUG=true
   ```
2. Restart OllamaMan
3. Check browser console (F12) for detailed logs
4. Report issues with logs attached

### Getting Help

- **GitHub Issues**: [Report bugs and request features](https://github.com/g023/g023-OllamaMan/issues)
- **Documentation**: Check this wiki first
- **Community**: Discuss on GitHub Discussions
- **Ollama Support**: For Ollama-specific issues, visit [ollama.com/help](https://ollama.com)

---

## Development

### Project Structure

```
g023-OllamaMan/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Chat.jsx
│   │   ├── ModelManager.jsx
│   │   ├── EmbeddingsGenerator.jsx
│   │   └── Dashboard.jsx
│   ├── services/
│   │   ├── ollamaAPI.js
│   │   └── storageService.js
│   ├── pages/
│   ├── styles/
│   ├── App.jsx
│   └── index.jsx
├── package.json
├── .env.example
└── README.md
```

### Tech Stack

- **Frontend**: React.js
- **Backend**: Node.js/Express (if applicable)
- **API Client**: Axios/Fetch
- **Styling**: CSS/SCSS or Tailwind CSS
- **State Management**: React Context or Redux

### Setting Up Development Environment

1. **Clone and install**
   ```bash
   git clone https://github.com/g023/g023-OllamaMan.git
   cd g023-OllamaMan
   npm install
   ```

2. **Create .env file**
   ```bash
   cp .env.example .env
   ```

3. **Start development server**
   ```bash
   npm start
   ```

4. **Run tests**
   ```bash
   npm test
   ```

### Code Style and Conventions

- **Naming**: camelCase for variables/functions, PascalCase for components
- **Comments**: JSDoc style for functions
- **Formatting**: Prettier (if configured)
- **Linting**: ESLint (if configured)

### Contributing Guidelines

1. Fork the repository
2. Create a feature branch
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Make your changes
4. Test thoroughly
5. Commit with clear messages
6. Push to your fork
7. Submit a pull request

### Building for Production

```bash
npm run build
```

This creates an optimized production build in the `build/` directory.

### Docker Development

Build and run with Docker:

```bash
docker build -t ollamaman-dev .
docker run -p 3000:3000 \
  -e REACT_APP_OLLAMA_HOST=http://localhost:11434 \
  -v $(pwd)/src:/app/src \
  ollamaman-dev
```

---

## FAQ

### General Questions

**Q: Is OllamaMan free?**
A: Yes, OllamaMan is open-source and free to use.

**Q: Can I use OllamaMan without installing Ollama?**
A: No, OllamaMan requires a running Ollama instance to function.

**Q: Do I need internet for OllamaMan?**
A: Once models are downloaded, OllamaMan works entirely offline. You only need internet to download new models.

**Q: Can I use OllamaMan on my phone?**
A: Yes, OllamaMan is web-based and works on any device with a modern browser.

**Q: Is my data private?**
A: Yes, all data stays local unless you configure remote connections. OllamaMan doesn't send data to external servers.

### Technical Questions

**Q: What models can I use with OllamaMan?**
A: Any model compatible with Ollama. See [Ollama Model Library](https://ollama.com/library) for available options.

**Q: How much disk space do I need?**
A: Depends on models. Small models: 2-4GB, Medium: 7-13GB, Large: 30-70GB+.

**Q: Can I run multiple models simultaneously?**
A: One model at a time per Ollama instance, but you can run multiple OllamaMan instances with different Ollama servers.

**Q: How do I use GPU acceleration?**
A: Install appropriate drivers (NVIDIA CUDA/ROCm) and configure in Ollama settings.

**Q: Can I connect to multiple Ollama servers?**
A: Yes, OllamaMan supports adding multiple server profiles and switching between them.

### Performance Questions

**Q: Why is text generation slow?**
A: Several factors: model size, hardware capabilities, system load, and current settings. Smaller models and better hardware improve speed.

**Q: How do I improve response times?**
A: Use smaller models, enable GPU acceleration, close background apps, or upgrade hardware.

**Q: Can I batch process queries?**
A: Yes, use the Batch Processing feature under Tools menu.

### Customization Questions

**Q: How do I create a custom model?**
A: Use the "Create Custom Model" feature. Define system prompts and parameters for your use case.

**Q: Can I fine-tune models?**
A: OllamaMan allows parameter adjustment. For true fine-tuning, use Ollama's Modelfile system directly.

**Q: Can I export and share custom models?**
A: Yes, export via the model customization interface or directly using Ollama commands.

---

## Additional Resources

### Official Links
- [Ollama Official Website](https://ollama.com)
- [Ollama Model Library](https://ollama.com/library)
- [Ollama Documentation](https://github.com/ollama/ollama)
- [GitHub Repository](https://github.com/g023/g023-OllamaMan)

### Related Tools
- [Gollama](https://github.com/sammcj/gollama) - CLI tool for model management
- [LiteLLM](https://github.com/BerriAI/litellm) - LLM abstraction layer
- [LangChain](https://www.langchain.com/) - Framework for LLM applications

### Learning Resources
- [Introduction to LLMs](https://ollama.com)
- [Local AI Development Guide](https://www.f22labs.com/blogs/how-to-use-local-llms-with-ollama-a-complete-guide/)
- [Ollama API Documentation](https://ollama.readthedocs.io/en/api/)

### Community
- [GitHub Issues](https://github.com/g023/g023-OllamaMan/issues)
- [GitHub Discussions](https://github.com/g023/g023-OllamaMan/discussions)
- [Ollama GitHub Discussions](https://github.com/ollama/ollama/discussions)

---

## Glossary

- **Ollama**: Platform for running LLMs locally
- **LLM**: Large Language Model - AI model trained on vast text data
- **Model**: Instance of an LLM with specific parameters
- **Embedding**: Vector representation of text
- **Tokenization**: Breaking text into smaller units
- **Temperature**: Parameter controlling randomness in responses
- **Quantization**: Process of reducing model precision for efficiency
- **API**: Application Programming Interface for programmatic access
- **REST**: Representational State Transfer - API architectural style
- **CORS**: Cross-Origin Resource Sharing - web security mechanism

---

## Support and Contribution

### Reporting Bugs

1. Search existing issues first
2. Provide detailed reproduction steps
3. Include system information
4. Attach logs if available
5. Use the bug report template

### Feature Requests

1. Check existing feature requests
2. Describe use case clearly
3. Explain expected behavior
4. Suggest implementation approach

### Getting Involved

- **Code Contributions**: Submit pull requests with clear descriptions
- **Documentation**: Improve this wiki with your knowledge
- **Bug Fixes**: Help resolve open issues
- **Testing**: Test new features and report feedback
- **Community**: Help other users in discussions

---

**Last Updated**: December 2024

For the latest information, visit the [GitHub Repository](https://github.com/g023/g023-OllamaMan)
