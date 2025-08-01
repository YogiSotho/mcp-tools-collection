# 🤖 AI & Machine Learning

MCP servers for AI platforms, machine learning tools, and intelligent services with advanced functionality for computer vision, data extraction, vector databases, and AI workflows.

## Featured Servers with Detailed Functionality

### 🔍 Computer Vision & Data Extraction

#### **AgentQL** 🔗 [GitHub](https://github.com/tinyfish-io/agentql-mcp)
**Web Data Extraction with Natural Language**
- **Primary Function**: Extract structured data from web pages using natural language prompts
- **Key Tool**: `extract-web-data` - Extract structured data from any URL using descriptive prompts
- **Use Cases**: 
  - Extract product information from e-commerce sites
  - Scrape news articles with specific data fields
  - Gather contact information from business websites
  - Parse search results into structured formats
- **Example**: "Extract the list of videos from YouTube search results, including title, author, views, and URL"
- **Requirements**: AgentQL API key from [dev.agentql.com](https://dev.agentql.com)

#### **VisionAgent MCP** 🔗 [GitHub](https://github.com/landing-ai/vision-agent-mcp)
**Comprehensive Computer Vision Toolkit**
- **Primary Function**: Advanced computer vision analysis through Landing AI's VisionAgent APIs
- **Key Tools**:
  - `agentic-document-analysis` - Parse PDFs/images to extract text, tables, charts, and diagrams with layout awareness
  - `text-to-object-detection` - Detect objects using natural language prompts ("all traffic lights") with bounding boxes
  - `text-to-instance-segmentation` - Create pixel-perfect masks using Florence-2 + SAM-2
  - `activity-recognition` - Recognize activities in videos with timestamps
  - `depth-pro` - High-resolution monocular depth estimation
- **Use Cases**:
  - Invoice processing and document digitization
  - Traffic monitoring and pedestrian detection
  - Agricultural analysis and crop monitoring
  - Video content analysis
  - 3D scene understanding
- **Requirements**: VisionAgent API key from [va.landing.ai](https://va.landing.ai)

#### **OpenCV** 🔗 [GitHub](https://github.com/GongRzhe/opencv-mcp-server)
**Computer Vision Operations**
- **Primary Function**: Access OpenCV computer vision functions through MCP
- **Use Cases**: Image processing, feature detection, object tracking

### 🗃️ Vector Databases & RAG

#### **Pinecone** 🔗 [GitHub](https://github.com/pinecone-io/pinecone-mcp)
**Vector Database Operations for AI Development**
- **Primary Function**: Connect AI assistants to Pinecone vector databases for RAG applications
- **Key Tools**:
  - `search-docs` - Search official Pinecone documentation
  - `list-indexes` - List all Pinecone indexes
  - `describe-index` - Get index configuration details
  - `describe-index-stats` - Get index statistics and namespaces
  - `create-index-for-model` - Create indexes with integrated inference models
  - `upsert-records` - Insert/update records with integrated inference
  - `search-records` - Semantic search with metadata filtering and reranking
  - `cascading-search` - Multi-index search with deduplication
  - `rerank-documents` - Rerank results using specialized models
- **Use Cases**:
  - Building RAG applications
  - Semantic search implementations
  - Knowledge base creation
  - Document similarity analysis
- **Requirements**: Pinecone API key from [console](https://app.pinecone.io)

#### **Pinecone Assistant** 
**Assistant-focused Vector Operations**
- **Primary Function**: Designed for AI assistants with relevant context from knowledge bases

### 🎤 AI Audio & Speech

#### **ElevenLabs** 🔗 [GitHub](https://github.com/mamertofabian/elevenlabs-mcp-server)
**Text-to-Speech AI**
- **Primary Function**: Convert text to natural-sounding speech using ElevenLabs API
- **Use Cases**: Voice generation, audiobook creation, accessibility tools

#### **Fish Audio** 🔗 [GitHub](https://github.com/da-okazaki/mcp-fish-audio-server)
**AI Audio Processing**
- **Primary Function**: Audio generation and processing capabilities

#### **Cartesia** 🔗 [GitHub](https://github.com/cartesia-ai/cartesia-mcp)
**Real-time Voice AI**
- **Primary Function**: Real-time voice synthesis and processing

#### **Kokoro TTS**
**Text-to-Speech Synthesis**
- **Primary Function**: Convert text to speech using Kokoro TTS models

### 🤖 LLM & AI Platforms

#### **Hugging Face** 🔗 [HuggingFace](https://huggingface.co/settings/mcp)
**AI Model Hub Integration**
- **Primary Function**: Access Hugging Face models and datasets
- **Use Cases**: Model inference, dataset access, AI experimentation

#### **Replicate** 🔗 [GitHub](https://github.com/deepfates/mcp-replicate)
**AI Model Platform**
- **Primary Function**: Run AI models through Replicate's cloud platform
- **Use Cases**: Image generation, model inference, AI workflows

#### **DeepSeek MCP Server** 🔗 [GitHub](https://github.com/DMontgomery40/deepseek-mcp-server)
**DeepSeek AI Integration**
- **Primary Function**: Access DeepSeek's AI capabilities

### 🧪 ML Ops & Experimentation

#### **ClearML MCP**
**Machine Learning Operations**
- **Primary Function**: ML experiment tracking and model management

#### **Comet Opik**
**ML Experiment Tracking**
- **Primary Function**: Track and manage machine learning experiments

#### **Optuna**
**Hyperparameter Optimization**
- **Primary Function**: Automated hyperparameter tuning for ML models

## Complete Server List (43 total)

### AGI/General AI
- **Agentr** - Agent development platform
- **Agentset** - RAG for your knowledge base connected to Agentset
- **AgentBay** - Agent marketplace and platform
- **AgentMode** - Agent operation modes and management
- **AgentRPC** - Connect to any function, any language, across network boundaries
- **AgentR Universal MCP SDK** - A Python SDK to build MCP Servers with built-in credential management
- **AiMCP** - AI-powered MCP server capabilities

### Audio & Speech AI
- **Cartesia** - Real-time voice AI synthesis
- **ElevenLabs** - Text-to-speech AI platform
- **Fish Audio** - AI audio processing and generation
- **Kokoro TTS** - Text-to-speech synthesis

### Computer Vision
- **AgentQL** - Web data extraction with natural language
- **OpenCV** - Computer vision operations
- **VisionAgent MCP** - Comprehensive computer vision toolkit

### Document & Text Processing
- **DeepL** - AI-powered translation services

### LLM Platforms & APIs
- **Deepseek_R1** - DeepSeek R1 model access
- **DeepSeek MCP Server** - DeepSeek AI integration
- **Hugging Face** - AI model hub and datasets
- **HuggingFace Spaces** - Hugging Face Spaces integration
- **Hyperbolic** - AI inference platform
- **LlamaCloud** - Llama model cloud platform
- **NetMind** - AI services platform
- **NetMind ParsePro** - Document parsing AI
- **Perplexity** - AI-powered search and answers
- **Qwen_Max** - Qwen language model access
- **Replicate** - AI model cloud platform

### ML Operations & Tools
- **AutoML** - Automated machine learning
- **ClearML MCP** - ML experiment tracking
- **Comet Opik** - ML experiment management
- **Optuna** - Hyperparameter optimization
- **Patronus AI** - AI model evaluation and safety

### Vector Databases & RAG
- **Pinecone** - Vector database operations
- **Pinecone Assistant** - Assistant-focused vector operations
- **Ragie** - RAG (Retrieval-Augmented Generation) platform

### Creative & Media AI
- **CreateveAI Nexus** - Creative AI platform
- **Flyworks Avatar** - Avatar generation and management
- **Image Generation** - AI image generation tools
- **Recraft** - AI-powered design and content creation

### Knowledge & Search
- **Inkeep** - Knowledge base and search platform
- **Supadata** - Data analysis and insights platform
- **Winston AI** - AI detection and analysis tools

- **Agent Frameworks:** AgentQL, AgentRPC, AgentBay, Agentset
- **Language Models:** DeepSeek, Qwen_Max, Hugging Face
- **Audio/Speech:** ElevenLabs, Fish Audio, Kokoro TTS
- **Computer Vision:** OpenCV, VisionAgent MCP, Image Generation
- **ML Platforms:** Replicate, Hyperbolic, LlamaCloud
- **ML Operations:** ClearML, Optuna, Comet Opik
- **Vector Search:** Pinecone, Ragie
- **Translation:** DeepL
- **AI Detection:** Winston AI, Patronus AI

---
*Part of the MCP Servers collection - extracted from https://github.com/modelcontextprotocol/servers*
