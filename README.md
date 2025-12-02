# FusionQBOT

A Streamlit-based chatbot application powered by LangChain and Ollama (LLaMA2 model). FusionQBOT provides an interactive interface for querying AI models locally.

## Features

- Interactive chatbot interface built with Streamlit
- Powered by Ollama's LLaMA2 model
- LangChain integration for prompt management
- LangSmith tracing support for debugging and monitoring

## Prerequisites

Before setting up the project, ensure you have the following installed:

1. **Python 3.10 or higher** - Check your version:
   ```bash
   python --version
   ```

2. **Ollama** - Required for running the LLaMA2 model locally
   - Download and install from: https://ollama.ai/
   - After installation, pull the LLaMA2 model:
     ```bash
     ollama pull llama2
     ```

3. **Git** (optional) - For cloning the repository

## Setup Instructions

### 1. Clone the Repository (if applicable)

```bash
git clone <repository-url>
cd chatbot
```

### 2. Create a Virtual Environment

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**
```cmd
python -m venv venv
venv\Scripts\activate.bat
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

This will install the following packages:
- `langchain_openai`
- `langchain_core`
- `langchain_community`
- `python-dotenv`
- `streamlit`

### 4. Configure Environment Variables

Create a `.env` file in the root directory of the project:

```bash
# .env
LANGCHAIN_API_KEY=your_langchain_api_key_here
```

**Note:** 
- If you don't have a LangChain API key, you can sign up at https://smith.langchain.com/
- The LangSmith tracing is optional but recommended for debugging

### 5. Verify Ollama is Running

Make sure Ollama is running and the `llama2` model is available:

```bash
ollama list
```

You should see `llama2` in the list. If not, run:
```bash
ollama pull llama2
```

## Running the Application

1. **Activate your virtual environment** (if not already activated):
   
   **Windows (PowerShell):**
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```
   
   **Windows (Command Prompt):**
   ```cmd
   venv\Scripts\activate.bat
   ```
   
   **macOS/Linux:**
   ```bash
   source venv/bin/activate
   ```

2. **Start the Streamlit application:**
   ```bash
   streamlit run app.py
   ```

3. **Access the application:**
   - The app will automatically open in your default web browser
   - If not, navigate to: `http://localhost:8501`

4. **Use the chatbot:**
   - Enter your question in the text input field
   - Press Enter or wait for the response
   - The chatbot will process your query using the LLaMA2 model

## Project Structure

```
chatbot/
├── app.py              # Main application file
├── requirements.txt    # Python dependencies
├── .env               # Environment variables (create this)
├── README.md          # This file
└── venv/              # Virtual environment (created during setup)
```

## Troubleshooting

### Issue: Ollama model not found
**Solution:** Ensure Ollama is installed and the llama2 model is pulled:
```bash
ollama pull llama2
```

### Issue: Module not found errors
**Solution:** Make sure your virtual environment is activated and dependencies are installed:
```bash
pip install -r requirements.txt
```

### Issue: Streamlit command not found
**Solution:** Ensure Streamlit is installed in your virtual environment:
```bash
pip install streamlit
```

### Issue: LangChain API key error
**Solution:** 
- Create a `.env` file in the project root
- Add your `LANGCHAIN_API_KEY` to the `.env` file
- Note: LangSmith tracing is optional - the app will work without it, but tracing features won't be available

### Issue: Port 8501 already in use
**Solution:** Streamlit will automatically try the next available port, or you can specify a different port:
```bash
streamlit run app.py --server.port 8502
```

## Dependencies

- **streamlit**: Web framework for the chatbot interface
- **langchain_openai**: LangChain integration for OpenAI (optional, for future OpenAI support)
- **langchain_core**: Core LangChain functionality
- **langchain_community**: Community integrations including Ollama
- **python-dotenv**: Environment variable management

## Notes

- The application uses Ollama's LLaMA2 model, which runs locally on your machine
- Ensure you have sufficient system resources (RAM) to run the LLaMA2 model
- The first query may take longer as the model loads into memory
- LangSmith tracing is enabled by default if `LANGCHAIN_API_KEY` is provided

## License

[Add your license information here]

## Support

For issues or questions, please [create an issue in the repository / contact support].

