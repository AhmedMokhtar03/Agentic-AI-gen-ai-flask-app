# GenAI Flask Customer Support Assistant

This project is a Flask-based web application that leverages Generative AI models from IBM WatsonX.ai to assist with customer inquiries. It provides a chat interface to interact with multiple LLMs (Llama, Granite, and Mistral) using LangChain for orchestration and structured output parsing.

## Features

- **Multi-Model Support**: Interact with three powerful AI models:
  - **Llama 3** (via IBM WatsonX)
  - **Granite** (IBM's enterprise-grade model)
  - **Mistral**
- **Structured JSON Output**: The assistant provides structured responses including:
  - **Summary**: A concise summary of the user's message.
  - **Sentiment Analysis**: A sentiment score from 0 (negative) to 100 (positive).
  - **Categorization**: Classification of the inquiry (e.g., billing, technical, general).
  - **Action items**: Recommendations for support representatives.
  - **Suggested Response**: A ready-to-use response for the customer.
- **Real-time Performance Tracking**: Displays the response time for each model generation.
- **Modern Responsive UI**: Built with HTML, CSS, and JavaScript for a seamless user experience.

## Project Structure

```text
genai_flask_app/
├── genai_flask_app/      # Main application directory
│   ├── app.py            # Flask server and routing logic
│   ├── model.py          # AI model initialization and prompt chains
│   ├── config.py         # System configuration and parameters
│   ├── capital.py        # Utility script
│   └── llm_test.py       # LLM testing script
├── static/               # Client-side assets
│   ├── script.js         # JavaScript logic for API integration
│   └── styles.css        # UI styling and design
├── templates/            # HTML templates
│   └── index.html        # Main dashboard UI
└── README.md             # Project documentation
```

## Setup and Installation

### Prerequisites

- Python 3.x
- IBM WatsonX.ai access.

> [!NOTE]
> If running within the Skill's Network Cloud IDE, the API key and credentials are automatically handled for you.

### Environment Configuration

Configure your `genai_flask_app/config.py` with the following variables:

- `PARAMETERS`: Inference parameters (e.g., temperature, max_new_tokens).
- `LLAMA_MODEL_ID`: IBM model ID for Llama 3 (e.g., `meta-llama/llama-3-2-8b-instruct`).
- `GRANITE_MODEL_ID`: IBM model ID for Granite (e.g., `ibm/granite-3-3-8b-instruct`).
- `MISTRAL_MODEL_ID`: IBM model ID for Mistral (e.g., `mistralai/mistral-small-24b-instruct-2503`).

### Installation

1. **Install dependencies**:

   ```bash
   pip install flask langchain-ibm langchain-core pydantic
   ```

2. **Run the application**:

   ```bash
   # Make sure you are in the project root
   python genai_flask_app/app.py
   ```

3. **Access the App**: Open your browser and navigate to `http://127.0.0.1:5000/`.

## Usage

1. Select the desired AI model from the sidebar/dropdown.
2. Enter your customer inquiry in the text field.
3. The AI will process the request and return its structured analysis and suggested response.
4. Review the category, sentiment score, and recommended next steps provided by the model.

## Technology Stack

- **Backend**: Flask (Python)
- **AI Orchestration**: LangChain, Pydantic
- **Model Provider**: IBM WatsonX.ai
- **Frontend**: HTML5, Vanilla CSS3, JavaScript
