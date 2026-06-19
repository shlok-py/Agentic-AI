We will start coding for the very first time, we are about to code our very first graph.

## Hello World Graph

![[Pasted image 20260110004711.png]]

**Objectives:**
1. Understand and define the AgentState structure
2. Create simple node functions to process and update state
3. Set up a basic LangGraph structure
4. Compile and invoke a LangGraph graph
5. Understand how data flows through a single-node in LangGraph


```
from typing import Dict, TypedDict
from langgraph.graph import StateGraph # framework helps you design and manage the flow of the tasks in your applications using a graph

# Create State of the Agent - AgentState - keeps track of your info as application runs

class AgentState(TypedDict):
	message : str

def greeting_node(state: AgentState) -> AgentState:
	"""
	Simple node that adds a greeting message to the state
	"""
	state['message'] = "Hey"  + state['message'] + "How is your day going"
	return state

graph = StateGraph(AgentState)

graph.add_node("greeter", greeting_node)
graph.set_entry_point("greeter")
graph.set_finish_point("greeter")

app = graph.compile()
```

```
# Code to visualize the graph

from IPython.display import Image, display
display(Image(app.get_graph().draw_mermaid_png()))
```

```
# run the graph

result = app.invoke({"message" : "Shlok"})
print(result["message"])

"""
OUTPUT:
Hey Shlok How is you day going
"""
```