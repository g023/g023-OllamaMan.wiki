# Ollama Manager Wiki

Welcome to the Ollama Manager Wiki! This comprehensive guide covers everything you need to know about g023's OllamaMan - Ollama Manager, a web-based dashboard for managing remote Ollama language model servers.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Overview

Ollama Manager is a comprehensive web-based dashboard designed to simplify the management and utilization of Ollama servers running on local networks or remote machines. It provides an intuitive graphical interface that eliminates the need for command-line interactions, making AI model deployment and usage accessible to users who prefer visual tools.

### What is [Ollama](https://github.com/ollama/ollama)?

Ollama is an open-source platform that enables running large language models locally on your hardware. It supports various model architectures and provides a REST API for programmatic access. Ollama Manager serves as a user-friendly frontend to this API.

### Key Capabilities

- **Model Management**: Browse, download, organize, and create custom AI models
- **Interactive Chat**: Conversational interface with advanced features
- **Text Generation**: Single-prompt completion tasks
- **Embeddings**: Vector representation generation and visualization
- **Server Monitoring**: Real-time status and performance metrics
- **Model Customization**: Create personalized models with fine-tuned parameters

## Features

### Core Functionality

#### 📊 Dashboard
- **Server Status Monitoring**: Real-time connection status and latency metrics
- **Model Statistics**: Overview of installed and running models
- **Storage Information**: Disk usage tracking for model storage
- **Quick Actions**: One-click access to common operations

#### 📦 Model Manager & Creator
- **Model Library**: Browse available models from the connected Ollama server
- **Download Management**: Pull models with progress tracking
- **Model Operations**: Delete, copy, and inspect model details
- **Search and Filter**: Find models by name or capabilities
- **Advanced Model Creation**: Create custom models with modified parameters
- **Parameter Tuning**: Adjust temperature, context size, sampling settings, and more
- **System Prompts**: Define AI behavior and personality
- **Prompt Templates**: Customize prompt formatting
- **Message Examples**: Add conversation examples for fine-tuning
- **Stop Sequences**: Define custom stopping conditions
- **Configuration Import/Export**: Save and load model configurations
- **Preview Mode**: Review model settings before creation

#### 🛠️ Model Creator
- **Custom Model Building**: Create personalized AI models from existing base models
- **Parameter Modification**: Fine-tune model behavior with comprehensive parameter controls:
  - **Core Parameters**: Temperature, context size, token limits
  - **Sampling Controls**: Top-k, top-p, min-p, typical-p for generation quality
  - **Repetition Management**: Penalty settings and sequence controls
- **System Prompt Integration**: Define AI personality and behavior patterns
- **Template Customization**: Control prompt formatting and structure
- **Example Conversations**: Add training examples for specialized behaviors
- **Stop Sequence Management**: Define custom termination conditions
- **Parameter Comparison**: Visual diff showing changes from source model
- **Configuration Management**: Import/export model configurations as JSON
- **Preview & Validation**: Review complete model setup before creation
- **Advanced Workflows**: Support for complex model configurations and fine-tuning

#### 💬 Advanced Chat Interface
- **Conversational AI**: Full-featured chat with context preservation
- **Streaming Responses**: Real-time text generation for immediate feedback
- **System Prompts**: Customize AI behavior with predefined personas
- **Parameter Tuning**: Adjust temperature, token limits, and sampling settings
- **Chat History**: Persistent conversation storage and retrieval

#### ✨ Text Generation
- **Prompt Engineering**: Single-turn text completion
- **Model Selection**: Choose from available models
- **Parameter Control**: Fine-tune generation settings
- **Output Formatting**: Clean display with syntax highlighting

#### 🎯 Embeddings Playground
- **Vector Generation**: Convert text to numerical representations
- **Visualization**: Interactive charts showing embedding distributions
- **Statistical Analysis**: Mean, min/max values, and dimensionality info
- **Model Compatibility**: Works with embedding-specialized models

#### 📋 API Logs
- **Request Tracking**: Monitor all API interactions
- **Performance Metrics**: Response times and error logging
- **Debugging Tools**: Inspect request/response data
- **Log Management**: Clear and filter log entries

### Advanced Features

#### ⚖️ Model Comparison
- **Side-by-Side Analysis**: Compare outputs from different models
- **Performance Metrics**: Token counts and generation times
- **A/B Testing**: Evaluate model responses for specific tasks

#### 🖥️ Integrated Terminal
- **Command Interface**: Direct access to Ollama CLI commands
- **Output Display**: Formatted terminal output in the web interface
- **Command History**: Recall and reuse previous commands

#### ⚙️ Comprehensive Settings
- **Theme Selection**: Light and dark interface modes
- **Server Configuration**: Dynamic Ollama host and port settings
- **Default Preferences**: Set default models and parameters
- **Auto-Refresh**: Configurable status update intervals
- **Notification Controls**: Manage alert preferences

#### 🔍 Spotlight Search
- **Global Navigation**: Quick access to all features
- **Model Search**: Find models across the registry
- **Command Shortcuts**: Keyboard-driven navigation

#### 🎨 User Interface
- **Window Management**: Draggable, resizable interface windows
- **Notification System**: Toast-style alerts for user feedback
- **Responsive Design**: Adapts to different screen sizes
- **Accessibility**: Keyboard navigation and screen reader support

## Installation

### System Requirements

- **Web Server**: Apache, Nginx, or any PHP-compatible server
- **PHP Version**: 7.4 or higher
- **Database**: SQLite (included) or MySQL/MariaDB
- **Ollama Server**: Running Ollama instance accessible via HTTP

### Quick Start

1. **Clone the Repository**
   ```bash
   git clone https://github.com/g023/g023-OllamaMan.git
   cd g023-OllamaMan
   ```

2. **Configure Web Server**
   - Point your web server document root to the project directory
   - Ensure PHP is enabled and configured

3. **Initialize Database**
   - Access `http://your-domain/api/init_db.php` in your browser
   - This creates the necessary database tables

4. **Configure Settings**
   - Open the application in your browser
   - Navigate to Settings and configure your Ollama server details

5. **Start Using**
   - The dashboard should now be fully functional

### Detailed Installation

For more detailed installation instructions, including Docker deployment and advanced configuration options, see the [Installation Guide](installation.md).

## Usage

### Getting Started

1. **Access the Dashboard**
   - Open your browser and navigate to the application URL
   - The main dashboard will display server status and model overview

2. **Connect to Ollama Server**
   - Go to Settings and configure the Ollama server host and port
   - Test the connection to ensure proper communication

3. **Explore Features**
   - Use the dock at the bottom to access different modules
   - Each window can be dragged, resized, and minimized

### Model Management

- **Browse Models**: Use the Model Manager to see available models
- **Download Models**: Click download buttons to pull models from the registry
- **Create Custom Models**: Use the Model Creator to build personalized models
- **Monitor Storage**: Check disk usage in the dashboard

### Chat and Generation

- **Start a Chat**: Open the Chat window and select a model
- **Generate Text**: Use the Generate window for single prompts
- **Adjust Parameters**: Fine-tune generation settings for different outputs

### Advanced Features

- **Compare Models**: Use the Model Comparison tool for A/B testing
- **View Embeddings**: Explore vector representations in the Embeddings window
- **Monitor Logs**: Check API interactions in the Logs window
- **Use Terminal**: Access Ollama CLI through the integrated terminal

## API Reference

Ollama Manager provides a RESTful API for programmatic access. The API endpoints mirror the Ollama API but include additional management features.

### Base URL
```
http://your-domain/api/
```

### Endpoints

- `GET /status.php` - Server status and model information
- `GET /models.php` - List available models
- `POST /models.php` - Download or delete models
- `POST /chat.php` - Send chat messages
- `POST /generate.php` - Generate text completions
- `POST /embed.php` - Generate embeddings
- `GET /history.php` - Retrieve chat history
- `GET /logs.php` - Access API logs

For detailed API documentation, see the [API Reference](api-reference.md).

## Configuration

### Server Configuration

Configure the Ollama server connection in the Settings window:

- **Host**: IP address or hostname of the Ollama server
- **Port**: Port number (default: 11434)
- **Timeout**: Connection timeout in seconds

### Application Settings

- **Theme**: Choose between light and dark modes
- **Auto-refresh**: Set intervals for status updates
- **Default Model**: Set preferred model for chat and generation
- **Notification Preferences**: Configure alert behavior

### Database Configuration

By default, the application uses SQLite. For MySQL/MariaDB:

1. Update `api/config.php` with database credentials
2. Run `api/init_db.php` to create tables

## Troubleshooting

### Common Issues

#### Connection Problems
- **Issue**: Cannot connect to Ollama server
- **Solution**: Check server address, port, and firewall settings
- **Debug**: Use the terminal window to test `ollama list`

#### Model Download Failures
- **Issue**: Models fail to download
- **Solution**: Check disk space and network connectivity
- **Debug**: Monitor logs for specific error messages

#### Performance Issues
- **Issue**: Slow response times
- **Solution**: Check server resources and network latency
- **Debug**: Use the dashboard status monitoring

### Getting Help

- **Logs**: Check the Logs window for detailed error information
- **Terminal**: Use the integrated terminal for direct Ollama commands
- **GitHub Issues**: Report bugs and request features on GitHub

## Contributing

We welcome contributions to Ollama Manager! Here's how to get involved:

### Development Setup

1. Fork the repository
2. Clone your fork: `git clone https://github.com/your-username/g023-OllamaMan.git`
3. Install development dependencies
4. Make your changes
5. Test thoroughly
6. Submit a pull request

### Guidelines

- Follow PHP coding standards
- Add tests for new features
- Update documentation
- Use meaningful commit messages

### Areas for Contribution

- UI/UX improvements
- New features and modules
- Performance optimizations
- Bug fixes
- Documentation updates

## Resources

- [Author's GitHub](https://github.com/g023)
- [Author's Twitter](https://x.com/g023dev)
- [Ollama GitHub Repository](https://github.com/ollama/ollama)

## License

Ollama Manager is released under the BSD 3-Clause License. See the [LICENSE](LICENSE) file for details.
