# Introduction
Build assistants that can call models and use tools to perform tasks.The Assistants API allows you to build AI assistants within your own applications. An Assistant has instructions and can leverage models, tools, and files to respond to user queries. The Assistants API currently supports three types of tools: Code Interpreter, File Search, and Function calling.
# Overview
Assistants API Integration Flow,
1. Create an Assistant by defining its custom instructions and picking a model.
2. Create a Thread when user starts a conversation.
3. Add Messages to the Thread as the user asks questions.
4. Run the Assistant on the Thread to generate a response by calling the model and the tools.
 
