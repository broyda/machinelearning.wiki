# 201
## Lecture 2 notes  
Use cases discussed:  
1. Simple stateless conversation with Gemini  
2. Asking Gemini to check and image and return description and features in a structured json format  
3. Concept of a chat - maintaining stateful details
4. How to switch between LLM (dev mode for testing versus production) - ```aisuite``` library provides wrapper
5. AI personas 
6. AI-to-AI communications. Protocols in development currently (examples, AIXP, OVII and UALink)    

## Lecture 3 notes  
Langchain - for LLM apps  
```
model.invoke()
model.string()
```
Langgraph - for agents  
LangGraph and LangSmith platform - Commercial  

# Deploy options
Gradio, civitai

## Lecture 6
Embedding models should not matter for regular usage, however, they matter a lot for domain specific use cases.  
Every embedding model has a specified length.  
Facenet. Convert image into embeddings, upload a fresh image and that searches the embeddings for a match. Can be done for audio.  

## Lecture 7 Tools
```
# Clears the chat from history
chat.rewind()
```
For Gemini:  
For workflows, curate the list of specific functions required for that particular step in the workflow using available_fns list.  
enable_automatic_function_calling=true automatically calls the function without programmatically calling them.    
Agents are advanced that they can verify and retrigger tools.  

## Lecture 8 Fine tuning models
Techniques  - PEFT, LORA  
RAG architecture has latency - integrating embedding system and then connect with the LLM. More tokens needed.  
No need for retrieval after fine tuning.  

## Lecture 10 CrewAI introduction
CrewAI greatly simplifies in prompt chaining using a workflow pattern. Output from previous function becomes input to the next function.  
```
self.state['city'] = random city name returned from LLM
```
@start  
@router  
@listen("success") and @listen("failure")  
obj.plot() generates a workflow diagram  

## Langgraph
add_conditional_edges() means that the nodes will be invoked only when LLM cannot answer user's query.  
Why single agent is inefficient?  
-May select the wrong tool   
-Gets slower and slower  
Multi agent architecture - Network, supervisor, hierarchical, customized