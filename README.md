

# sandboxed-ml-agent
Code and data for "[Sandboxed AI Agents with GPU Access: Simpler Than You Think](https://medium.com/@moh.murr/sandboxed-ai-agents-with-gpu-access-simpler-than-you-think-f3386a4f3754)" blog post. An OpenHands agent with GPU access that completes ML tasks. Part of [Ouroboros](https://github.com/August-Murr/Ouroboros).

## Usage
Before running, update the placeholder paths in `files/OpenHands_Modal_Agent.py` to point to your local OpenHands configuration (`agent_settings.json`) and Kaggle credentials (`kaggle.json`). Then launch the sandboxed agent:

```bash
python files/OpenHands_Modal_Agent.py
```
