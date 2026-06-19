## Simple Bot

 **Objectives**:
 1. defines state structure with a list of HumanMessage objects
 2. Initialize a GPT-4o model using LangChain's ChatOpenAI
 3. Sending and handling different types of messages
 4. Building and compiling the graph of the Agent

**Main Goal**: How to integrate LLMs in our Graphs

```
from typing import TypedDict, List
from langchain_core.messages import HumanMessage
from langchain_openai import ChatOpenAI
from langgraph.graph improt StateGraph, START, END
from dotenv import load_dotenv # used to store secret stuff like API keys

load_dotenv()

class AgentState(TypedDict):
	messages: List[HumanMessage]

llm = ChatOpenAI(model = "gpt-4o")

def process(state: AgentState) -> AgentState:
	response = llm.invoke(state["messages"])
	print(response.content)
	return state

graph = StateGraph(AgentState)
graph.add_node("process", process)
graph.add_node(START, "process")
graph.add_edge("process", END)
agent=graph.compile()

user_input = input("Enter: ")
agent.invoke({"messages": [HumanMesage(content=user_input)]})
```