## Looping Graph
**Objectives**
1. Implement looping logic to route the flow of data back to the nodes
2. Create a single conditional edge to handle decision-making and control graph flow.
**Main Goal**: Coding up Looping logic

```
from typing import TypedDict, Dict, List
import random
from langgraph.graph import StateGraph, END

class AgentState(TypedDict):
	name: str
	number: List[int]
	counter: int

def greeting_node(state: AgentState) -> AgentState:
	"""
	Greeting node which says hi to a person
	"""
	state['name'] = f"Hi there, {state['name']}"
	state['counter'] = 0
	
	return state

def random_node(state: AgentState) -> AgentState:
	"""
	Generates a random number from 0 to 10
	"""
	state['number'].append(random.randint(0,10))
	state['counter'] += 1
	
	return state

def should_continue(state: AgentState) -> AgentState:
	"""
	function to decide what to do next
	"""
	if state["counter"]< 5:
		print("Entering Loop", state["counter"])
		return "loop" #continue looping
	else:
		return "exit" #exit the loop

# graph trajectory: greeting -> random -> random -> random -> random -> random -> END
graph = StateGraph(AgentState)

grap.add_node("greet", greeting_node)
graph.add_node("random", random_node)
graph.add_edge("greet", "random")

graph.add_conditional_Edges(
"random",
should_continue,
{
"loop": "random",
"exit": END
})

graph.set_entry_point("greeting")

app = graph.compile()

from IPython.display import Image, display
display(Image(app.get_graph().draw_mermaid_png()))

app.invoke({"name":"Vaibhav", "number":[], "counter": 1)
```

