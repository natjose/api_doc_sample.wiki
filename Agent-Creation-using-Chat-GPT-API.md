# Introduction
Build assistants that can call models and use tools to perform tasks.The Assistants API allows you to build AI assistants within your own applications. An Assistant has instructions and can leverage models, tools, and files to respond to user queries. The Assistants API currently supports three types of tools: Code Interpreter, File Search, and Function calling.
# Overview
Assistants API Integration Flow,
1. Create an Assistant by defining its custom instructions and picking a model.
2. Create a Thread when user starts a conversation.
3. Add Messages to the Thread as the user asks questions.
4. Run the Assistant on the Thread to generate a response by calling the model and the tools.
# Create Assistant
`POST https://api.openai.com/v1/assistants` 
## Request Body
* model ID
* name
* description
* instructions
* tools
* tools_resources
* metadata
* temperature
* top_p
## Sample Reuqest
> `curl "https://api.openai.com/v1/assistants" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "OpenAI-Beta: assistants=v2" \
  -d '{
    "instructions": "You are a personal math tutor. When asked a question, write and run Python code to answer the question.",
    "name": "Math Tutor",
    "tools": [{"type": "code_interpreter"}],
    "model": "gpt-4-turbo"
  }'> `
