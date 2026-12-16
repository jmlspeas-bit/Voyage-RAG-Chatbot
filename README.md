# Voyage Travel Policy RAG Chatbot

A Retrieval-Augmented Generation (RAG) chatbot that answers employee questions using the Voyage Travel & Refund Policy.

The project demonstrates document loading, strategic text chunking, vector embeddings, semantic retrieval, prompt design, response generation, evaluation, and experiment tracking.

## Project Overview

The Voyage Travel Policy Assistant answers questions about:

- Flight cancellations and refunds
- Saver, Standard, and Premium fare rules
- Voyage Credits
- Baggage fees
- Force majeure exceptions
- Refund processing times
- Customer support contact information

The chatbot is designed to use only information retrieved from the provided travel policy. If a question is outside the policy, the assistant should refuse to answer rather than inventing information.

## Files

```text
.
├── rag-notebook.ipynb
├── travel_policy.txt
└── README.md
```
rag-notebook.ipynb
The Jupyter Notebook contains the complete RAG workflow, including:
- Loading the travel policy
- Inspecting the source document
- Splitting the document into meaningful sections
- Creating vector embeddings
- Storing documents in Chroma
- Configuring a retriever
- Building the chatbot chain
- Testing the chatbot
- Evaluating response correctness
- Testing refusal behavior
- Comparing different retrieval values for k
- Tracking experiments
travel_policy.txt
The source document containing the Voyage Travel & Refund Policy.
Technologies Used
- Python
- Jupyter Notebook
- pandas
- LangChain
- OpenAI Chat Models
- OpenAI Embeddings
- Chroma Vector Database
- Markdown Header Text Splitter
- Cosine Similarity
- Retrieval-Augmented Generation
- LLM evaluation
How the RAG Pipeline Works
Travel Policy
      ↓
Document Inspection
      ↓
Markdown-Based Text Chunking
      ↓
OpenAI Embeddings
      ↓
Chroma Vector Database
      ↓
Similarity Search
      ↓
Retrieved Policy Context
      ↓
Prompt Template
      ↓
GPT-4o-mini
      ↓
Policy-Based Answer
Text Chunking Strategy
The policy is written using Markdown headings. The notebook uses MarkdownHeaderTextSplitter to divide the document according to its structure:
- # Title
- ## Section
- ### Subsection
This approach keeps related policy content together and preserves the section metadata for each chunk.
Embedding and Retrieval
The project uses the OpenAI text-embedding-3-small model to convert policy chunks into numerical vectors.

Chroma stores these vectors and uses cosine similarity to identify the policy sections most relevant to a user's question.

The initial retriever returns one result:
retriever = vector_db.as_retriever(search_kwargs={"k": 1})
The notebook then tests an expanded retriever that returns three results:
tuned_retriever = vector_db.as_retriever(search_kwargs={"k": 3})
The two configurations are compared using an experiment log.
Language Model Configuration
The chatbot uses:
ChatOpenAI(    model="gpt-4o-mini",    temperature=0)
A temperature of 0 is used to encourage consistent and deterministic answers.
Prompt Guardrails
The assistant is instructed to:
1. Answer only from the retrieved policy context.
2. Avoid using outside knowledge.
3. State when the answer is not available in the policy.
4. Maintain a professional and concise tone.
These instructions help reduce unsupported answers and hallucinations.
Evaluation
The notebook includes a golden test set containing questions that test both answer accuracy and refusal behavior.

Example correctness questions include:
- Can I get a refund for a Saver ticket?
- What is the refund policy for a Standard ticket cancelled 24 hours before departure?
- How many checked bags are included for Business class?
Example refusal questions include:
- What is the policy on quantum teleportation?
- What is the best pizza in Rome?
Each response is evaluated as either:
- PASS
- FAIL
The notebook uses LangChain evaluators to assess:
- Whether the answer matches the reference answer
- Whether the assistant correctly refuses out-of-scope questions
Experiment Tracking
The notebook records experiment information in a pandas DataFrame, including:
- Timestamp
- Model name
- Chunking strategy
- Experiment name
- Retrieval value for k
- Pass rate
This makes it possible to compare different RAG configurations and determine which produces better results.
Installation
Install the required Python packages:
pip install pandas langchain langchain-openai langchain-community langchain-text-splitters chromadb jupyter
OpenAI API Key
Set your OpenAI API key before running the notebook.
Windows PowerShell
$env:OPENAI_API_KEY="your-api-key"
macOS or Linux
export OPENAI_API_KEY="your-api-key"
Do not commit your API key to GitHub.
Running the Project
1. Place rag-notebook.ipynb and travel_policy.txt in the same folder.
2. Install the required dependencies.
3. Configure the OPENAI_API_KEY environment variable.
4. Open the notebook in Jupyter Notebook, JupyterLab, or VS Code.
5. Run the notebook cells in order.
6. Review the chatbot responses, evaluation results, and experiment comparison table.
Start Jupyter Notebook with:
jupyter notebook
Example Questions
Can I get a refund for a Saver ticket?
Expected behavior:
Saver fares are non-refundable unless the airline cancels the flight.
What is the refund policy for a Standard ticket cancelled 24 hours before departure?
Expected behavior:
A cancellation within 48 hours of departure results in a 50% cancellation fee. The remaining 50% is issued as Voyage Credits.
What is the best pizza in Rome?
Expected behavior:
The assistant should explain that the information is not available in the Voyage Travel Policy.
Key Learning Outcomes
This project demonstrates practical experience with:
- Retrieval-Augmented Generation
- Semantic search
- Vector databases
- Text embeddings
- LangChain pipelines
- Prompt engineering
- LLM evaluation
- Hallucination reduction
- Retrieval tuning
- Experiment tracking
- Policy-based chatbot development
Limitations
- The vector database is created in memory each time the notebook runs.
- The chatbot can only answer questions covered by the travel policy.
- Evaluation results depend on the language model evaluator.
- The project requires an active OpenAI API key.
- The notebook is designed as a prototype and does not include a production web interface.
- The source policy is a single text document rather than a larger document collection.
Potential Improvements
Future improvements could include:
- Persisting the Chroma database
- Adding citations to retrieved policy sections
- Building a Streamlit or FastAPI interface
- Adding conversation history
- Supporting multiple policy documents
- Adding automated regression testing
- Comparing additional embedding models
- Testing different chunk sizes
- Adding metadata filtering
- Implementing user authentication
- Adding logging and monitoring
- Deploying the chatbot as a web application
Author
Created as a practical demonstration of Retrieval-Augmented Generation, semantic search, and LLM evaluation using a travel policy knowledge base.

Is this conversation helpful so far?
