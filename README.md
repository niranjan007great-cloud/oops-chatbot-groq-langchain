A conversational AI chatbot that answers Object-Oriented Programming (OOPs) questions using fine-tuned prompt-response data combined with Groq's LLaMA3 language model.
Built using Python with Pandas, LangChain, and ChatGroq API integrated in Google Colab
Created a custom fine-tuning dataset of 10 OOPs-related prompt-response pairs saved as a CSV
Topics covered include classes, objects, constructors, destructors, polymorphism, and access specifiers
Loaded fine-tuning data dynamically from CSV and converted it into a dictionary for fast lookup
Built a keyword-matching logic to find relevant answers from the custom dataset first
Falls back to Groq's LLaMA3-8b-8192 model via LangChain when no matching prompt is found
Runs as an interactive terminal-based chat loop with a clean exit option
Combines rule-based responses with generative AI for accurate and context-aware answers
Fine-tuning data includes C++ code examples for constructors, polymorphism, and access specifiers
Useful as a domain-specific educational chatbot for learning OOPs concepts interactively.
