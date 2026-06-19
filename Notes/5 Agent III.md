### Sequential Graph
**Objectives**
1. Create multiple nodes that sequentially process and update different parts of the state
2. Connect node together in a graph
3. Invoke the Graph and see how the state is transformed step-by-step.
**Main Goal**: Create and handle multiple Nodes.

```
from typing import TypedDict
from langgraph.graph import StateGraph

class AgentState(TypedDict):
	name: str
	age: str
	final: str

def first_node(state:AgentState) -> AgentState:
	"""
	This is the first node of a sequence
	"""
	state["final"] = f"Hi {state["name"]}"
	return state

def second_node(state:AgentState) -> AgentState:
	"""
	This is the second node of our sequence
	"""

	state["final"] = state["final"] + f"Your are a {state["age"]} years old!"
	return state

graph = StateGraph(AgentState)

graph.add_node("first_node", first_node)
graph.add_node("second_node", second_node)

graph.set_entry_point("first_node")
graph.add_edge("first_node", "second_node")
graph.set_finish_point("second_node")

app = graph.compile()

from IPython.display import Image, display
display(Image(app.get_graph().draw_mermaid_png()))

result = app.invoke({"name": "Charlie", "age": 10})
print(result)

"""
OUTPUT:
{'name':'Charlie', 'age': 20, 'final': 'Hi Charlie! You are 20 years old!'}
"""
```
