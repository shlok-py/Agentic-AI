### Multiple Inputs Graph

**Objectives**:
1. Define a more complex AgentState
2. Create a proceing node that performs operations onlist data
3. Set up a LangGraph that processes and outputs computed results.
4. Invoke the graph with structured inputs and retrieve outputs.
**Main Goal**: Learn hot to handle multiple inputs

```
from typing import TypedDict, List
from langgraph.graph import StateGraph

class AgentState(TypedDict):
	values: List[int]
	name: str
	result: str

def process_values(state: AgentState) -> AgentState:
	"""
	This function handles multiple different inputs
	"""
	state["result"] = f"Hi there, {state["name"]! your sum = {sum(state["values"])}}"
	return state
	
graph = StateGraph(AgentState)	

graph.add_node("processor", process_values)
graph.set_entry_point("processor") # set the starting node
graph.set_finish_point("processor") # Set the ending node

app = graph.compile() #compiling the graph


from IPython.display import Image, display
display(Image(app.get_graph().draw_mermaind_png()))

answers = app.invoke({"values": [1,2,3,4], "name":"steve"})

print(answers)

"""
OUTPUT:
{'values':[1,2,3,4], 'name': 'steve', 'result': 'Hi there Steve! Your sum = 10'}
"""
```

