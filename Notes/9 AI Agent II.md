## ChatBot
**Objectives**
1. use different message types - HumanMessage, AIMessage
2. Maitain full conversation history using both message types
3. User GPT-4o model using Langchains ChatOpenAI
4. Create a sophisticated conversation loop
**Main Goal**: Create a for of memory for our Agent


```
import os
from typing import TypedDict, List, Union
from langgraph.graph import StateGraph, START, END
from langchain_openai import ChatOpenAI
from langchain_core.messages import AIMessage, HumanMessage
from dotenc import load_dotenv

load_dotenv()


class AgentState(TypedDict):
	message: List[Union[HumanMessage, AIMessage]]
	
llm = ChatOpenAI(model = "gpt-4o")

def process(state:AgentState) -> AgentState:
	""" THis node will solve the request you input"
	respone = llm.invoke(state["messages"])
	state['messages'].append(AIMessage(contect=reponse.content))
	print({response.content})
	return state
	
graph = StateGraph(AgentState)
graph.add_node("process", process)
graph.add_edge(START, "process")
graph.add_edge("process", END)

app = graph.compile()

conversation_history = []

user_input = input("Enter:")

while user_input != "exit":
	conversation_history.append(HumanMessage(content = User_input))
	result = agent.invoke({"messages":conversation_history})
	
	print(result["messages"])
	conversation_history = result["messages"]
	
	user_input = input("Enter:")
```