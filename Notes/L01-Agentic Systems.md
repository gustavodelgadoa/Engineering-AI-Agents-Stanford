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
---
### Key Components
![Diagram](../Diagrams/L01-Agentic%20Systems/Agents-Key%20Components.png)

---
### Planning & Reasoning - What does it mean for Large Language Models to reason & how does it help Agents? 
- **How humans reason:** includes mental processes such as deduction, planning, and analogy that typically all humans do for different tasks.
- **How Large Language Models reason:** includes intermediate generations that imitate various human mental processes(chain of thought).
- **How Agents reason:** includes internal actions that update an Agents own state.

### Why is reasoning helpful for Agents? 
![Diagram](../Diagrams/L01-Agentic%20Systems/Agents-Reasoning.png)
- An agent does better when it thinks in language before it acts, instead of going straight from what it sees to what it does.
- **Without Reasoning**, an agent jumps from Obs t -> Act t, which makes no logical sense.
    - An Agent that maps observations directly to actions would have to have those steps memorized, as soon as a new scenario comes up, it'll get it wrong.
- **With Reasoning**, one hard jump becomes a series of small, easy steps where each step draws on general knowledge that a language model has. 
    
    **1. Goal:** the dish should be savory.
    
    **2. Problem:** ran out of salt.
    
    **3. Common Sense:** soy sauce is salty and can be a replacement of salt.
    
    **4. Memory:** soy sauce is stored in cabinet to right.
    
    **5. So:** turn right, then cabinet and table come into view, open cabinet.
- **Why reasoning to action helps**
    
    **1. Generalization:** 
        
    - It helps the agent generalize the scenario. 
    - If it hasn't seen an exact scenario before, it can work out what to do from general knowledge. 
    - It lets an agent handle situations that weren't in its training data.
    
    **2. Alignment:** 
    
    - It helps keep an agents actions tied to the actual goal rather than following surface patterns. 
    - It helps make an agents behavior readable to humans, in the case its reasoning is wrong, you can see where it went wrong and correct it.
    - Allows human to steer an agent by editing or guiding its thoughts.
    
- **What are Reflexion Agents?**
    - Its when Agents verbally reflect on task feedback signals, then maintain their own reflective text to induce better decision-making.
    - i.e. when a person fails at something, they ask themselves why it failed, they draw up a lesson and keep it in mind for enxt time.
    - In ordinary reinforcement learning, a failure produces a number(a reward), and the model is retrained on it, in Reflexion, a failure produces a written lesson that goes into the prompt on the next attempt.
    - The learning happens in the text, not in the model.
---
### Memory - an agent that runs for a long time builds up more history than it can fit in its prompt, hence it needs a memory system outside the model.
![Diagram](../Diagrams/L01-Agentic%20Systems/Agents-Memory.png)
- **High level solution:** Store everything outside the model, and bring in only what matters right now.

- **Generative Agents Research:** Comes from Stanfords Smallville paper, where 25 LLM driven characters living in a sim town went to work, chatted, and formed relationships, and created events without anyone scripting it. To act like believable people, each character needed memory.