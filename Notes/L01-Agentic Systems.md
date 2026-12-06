# Lecture 1: Agentic Systems

### Learning Objective: Become familiar with agent loops on top of LLMs, their key components, and current problems regarding agent training and evaluation.

## Agents

### Workflows
- Systems where Large Language Models and tools are orchestrated through predefined code paths.

### Agents
- Systems where Large Language Models dynamically direct their own processes and tool usage.
- These systems maintain control over how they accomplish tasks.



### Agent Loops
- It's an execution cycle thats wrapped around a Large Language Model, where the model repeatedly thinks -> calls tools -> observes the results -> Decides what to do next. 
    - Next: keep thinking and calling tools until task finished OR stopping rule triggers. 

### Key Components
![Diagram](../Diagrams/L01-Agentic%20Systems/Agents-Key%20Components.png)
