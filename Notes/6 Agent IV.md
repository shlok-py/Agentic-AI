## Conditional Graph
**Objectives**:
1. Implement conditional logic to route the flow of data to different nodes
2. use START and END nodes to manage entry and exit points explicitly.
3. Design multiple nodes to perform different operations (addition, subtraction.)
**Main Goal** : How to use "add_conditional_edges()"


```
 from typing import TypedDict
 from langgraph.graph import StateGraph, START, END
 
 class AgentState(TypedDict):
	 number1: int
	 operation: str
	 number2: int
	 finalnumber: int

def adder(state:AgentState) -> AgentState:
	"""
	THis node adds the 2 numbers
	"""
	state["finalnumber"] = state["number1"] + state["number2"]
	return state

def subtractor(state:AgentState) -> AgentState:
	"""
	This node subs the 2 numbers
	"""
	state["finalnumber"] = state["number1"] - state["number2"]
	return state

def decide_next_node(state: AgentState) -> AgentState:
	"""
	This node will select the next node of the graph
	"""
	if state["operation"] == "+":
		return "addition_operation"
	elif state["operation"] == "-":
		return "subtraction_operation"

graph = StateGraph(AgentState)

graph.add_node("addition", adder)
graph.add_node("subtraction", subtractor)
graph.add_node("router", lambda state:state) #passthrough function

graph.add_edge(START, "router")
graph.add_conditional_edge("router",
							decide_next_node,
							{
							"addition_operation": "addition",
							"subtraction_operation": "subtraction"
							})
graph.add_edge("addition", END)
graph.add_end("subtraction", END)

app = graph.compile()

from IPython.display import display, image
display(Image(app.get_graph().draw_mermaid_png()))

initial_state_1 = AgentState(number1 = 10, operations = "-", number2 = 5)
print(app.invoke(initial_state_1))

"""
OUTPUT:
{'number1':10, 'operation':'-', 'number2':5, 'finalnumber':5}
"""
```