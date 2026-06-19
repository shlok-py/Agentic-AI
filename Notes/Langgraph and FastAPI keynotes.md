## The architectural blueprint
- DONOT defines langgraph inside the FASTAPI route handler. This leads to performance issues and messy code
- **The Pattern: Compile Once, Invoke Many**
	- Deefine and compile you graph globally or in a dependency module, creating a Runnable Object. The FastAPI router then simply call methods on this pre-caompiles runnable.
- **Visualizing the flow:**
	- The `astream_events` vs `invoke` :in complex scenarios, you rarely just "run" the agents. You uually want to observe it. Therefore, your FastAPI routes will typically call `graph.astream_events(...)` or `graph.astream(...)` rather than just `graph.invoke(...)`.
	- If you rebuild graph on every request, you lose the ability to easily share resources (like database connections) and you add uneccessary overhead. Seperating them allows you to inject dependencies into the graph at runtime.