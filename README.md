# AI Chatbot No-Code Builder

A visual, no-code application for building AI-powered chatbots using a node-based workflow system.

## Project Overview

This project provides a no-code interface for creating intelligent chatbots by connecting pre-built components in a visual workflow editor. Users can design conversational AI systems without writing any code.

## Features

- **Visual Workflow Builder**: Drag-and-drop interface for designing chatbot flows
- **Component Library**: Pre-built nodes for common AI operations:
  - **ChatInput**: User input handling
  - **SplitText**: Text processing and data splitting
  - **AstraDB**: Vector database integration for semantic search
  - **ParserComponent**: Output formatting and data parsing
- **Data Pipeline**: Connect components to create data transformation flows
- **Database Integration**: Built-in AstraDB support for RAG (Retrieval Augmented Generation) capabilities

## Architecture

### Core Components

1. **ChatInput Node**: Receives user messages and passes them through the pipeline
2. **SplitText Node**: Processes raw text data and creates embeddings for semantic search
3. **AstraDB Node**: Stores and retrieves embeddings from a vector database
4. **ParserComponent**: Formats the final response

### Workflow Flow

```
Text Data → SplitText → AstraDB ← ChatInput
                           ↓
                    ParserComponent → Response
```

## File Structure

```
s1-build-ai-chatbot-with-no-code/
├── execrise2.json          # Visual workflow configuration
├── Style Guide for Python Code.pdf  # Python coding standards
└── README.md              # This file
```

## Configuration File

The `execrise2.json` file contains:
- **Nodes**: Component definitions with their configurations
- **Edges**: Connections between components defining data flow
- **Data Types**: Input/output type specifications for each component

## Getting Started

1. **Open the Workflow**: Load `execrise2.json` in the visual editor
2. **Understand the Flow**: Review the connected components and their data flow
3. **Customize Components**: Modify component configurations as needed
4. **Deploy**: Export and deploy to your AI chatbot platform

## Component Reference

### ChatInput
- **Type**: User interface component
- **Output**: Message object
- **Purpose**: Captures user queries

### SplitText
- **Type**: Data processing component
- **Input**: Raw text data
- **Output**: DataFrame with processed text
- **Purpose**: Tokenizes and prepares text for embedding

### AstraDB
- **Type**: Vector database connector
- **Inputs**: 
  - `ingest_data`: DataFrame for storing
  - `search_query`: Message for semantic search
- **Output**: DataFrame with results
- **Purpose**: Semantic search over vector embeddings

### ParserComponent
- **Type**: Output formatter
- **Input**: DataFrame
- **Output**: Formatted response
- **Purpose**: Structures data for final response

## Technology Stack

- **Frontend**: Visual workflow editor (React-based graph visualization)
- **Backend**: Node.js or Python backend
- **Database**: Astra DB (Cassandra-based vector database)
- **AI/ML**: Embedding generation and semantic search

## Use Cases

- Customer support chatbots with knowledge base search
- FAQ automation with semantic matching
- Document Q&A systems
- Context-aware conversational AI

## Requirements

- Vector database account (Astra DB)
- API keys for embedding models
- Sufficient data for the knowledge base

## Next Steps

1. Configure AstraDB connection parameters
2. Prepare and upload training data
3. Test the chatbot with sample queries
4. Fine-tune component parameters for optimal performance

## Notes

- Refer to the `Style Guide for Python Code.pdf` for code style guidelines
- Ensure all components are properly connected before deployment
- Test with diverse user queries to validate the workflow

---

For questions or issues, refer to the project documentation or contact the development team.
