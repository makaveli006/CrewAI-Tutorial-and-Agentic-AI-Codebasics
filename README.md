# CrewAI Tutorial and Agentic AI Codebasics

A comprehensive tutorial repository for learning CrewAI and Agentic AI systems, based on the Codebasics tutorial series. This project demonstrates how to build multi-agent systems using CrewAI with both OpenAI and Google Gemini language models.

## 🚀 Overview

This repository contains practical examples and tutorials for building AI agents using CrewAI, a framework for orchestrating role-playing autonomous AI agents. The project showcases various agent configurations, from simple single agents to complex multi-agent crews working collaboratively.

## 📁 Project Structure

```
CrewAI Tutorial and Agentic AI Codebasics/
├── Crewai_Gemini/          # Examples using Google Gemini models
│   ├── 1.email_agent.ipynb
│   ├── 2.email_agent_with_tool.ipynb
│   ├── 3.crew_multi_agent.ipynb
│   ├── 4.crew_with_serper_websearch.ipynb
│   ├── 5.agent_with_yaml.py
│   ├── 6_memory_enabled_chat.py
│   ├── config/
│   │   ├── agents.yaml
│   │   └── tasks.yaml
│   └── MarketingResearchCrew/
├── Crewai_OpenAI/          # Examples using OpenAI models
│   ├── [Similar structure to Gemini]
│   └── MarketingResearchCrew/
└── README.md
```

## 🎯 Features

### 1. **Basic Agent Examples**

- **Email Agent**: Simple agent for email-related tasks
- **Tool-Enhanced Agent**: Agent equipped with external tools
- **Multi-Agent Crew**: Multiple agents working together
- **Web Search Integration**: Agents with Serper API for web searches

### 2. **Configuration-Driven Agents**

- YAML-based agent and task configuration
- Flexible role and goal definitions
- Easy customization of agent behaviors

### 3. **Memory-Enabled Systems**

- Persistent memory across conversations
- Context-aware agent interactions

### 4. **Marketing Research Crew**

Complete marketing automation system featuring:

- Market research and analysis
- Competitor analysis
- Content strategy development
- SEO optimization
- Budget allocation planning
- Social media content creation

## 🔧 Technologies Used

- **CrewAI**: Multi-agent orchestration framework
- **Google Gemini 2.0 Flash**: Advanced language model
- **OpenAI GPT**: Alternative language model option
- **Serper API**: Web search capabilities
- **Python**: Core programming language
- **Jupyter Notebooks**: Interactive development environment

## 📋 Prerequisites

- Python 3.13.3 or higher
- API keys for:
  - Google Gemini (for Gemini examples)
  - OpenAI (for OpenAI examples)
  - Serper API (for web search functionality)

## 🛠️ Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd "CrewAI Tutorial and Agentic AI Codebasics"
   ```

2. **Choose your preferred model implementation**

   ```bash
   # For Gemini implementation
   cd Crewai_Gemini

   # OR for OpenAI implementation
   cd Crewai_OpenAI
   ```

3. **Install dependencies using uv (recommended)**

   ```bash
   uv sync
   ```

   Or using pip:

   ```bash
   pip install crewai[tools] ipykernel ipywidgets
   ```

4. **Set up environment variables**
   Create a `.env` file with your API keys:
   ```
   GEMINI_API_KEY=your_gemini_api_key
   OPENAI_API_KEY=your_openai_api_key
   SERPER_API_KEY=your_serper_api_key
   ```

## 🎓 Tutorial Progression

### Beginner Level

1. **1.email_agent.ipynb** - Basic single agent setup
2. **2.email_agent_with_tool.ipynb** - Adding tools to agents
3. **5.agent_with_yaml.py** - Configuration-driven agents

### Intermediate Level

4. **3.crew_multi_agent.ipynb** - Multi-agent collaboration
5. **4.crew_with_serper_websearch.ipynb** - Web search integration
6. **6_memory_enabled_chat.py** - Implementing agent memory

### Advanced Level

7. **MarketingResearchCrew/** - Complete business use case implementation

## 🎯 Key Learning Outcomes

- Understanding CrewAI framework fundamentals
- Building single and multi-agent systems
- Configuring agents with YAML files
- Integrating external tools and APIs
- Implementing agent memory and persistence
- Creating real-world business applications

## 🔍 Agent Configurations

### Research Agent

- **Role**: Research Specialist
- **Goal**: Find interesting and factual data about given topics
- **Model**: Gemini 2.0 Flash / OpenAI GPT

### Writer Agent

- **Role**: Creative Writer
- **Goal**: Create engaging blog summaries from research
- **Model**: Gemini 2.0 Flash / OpenAI GPT

## 📊 Use Cases Demonstrated

1. **Content Research and Writing**
2. **Market Analysis**
3. **Competitor Research**
4. **SEO Strategy Development**
5. **Social Media Content Planning**
6. **Budget Allocation**
7. **Web Search and Information Gathering**

## 🤝 Contributing

This project is based on the Codebasics tutorial series. Feel free to:

- Add new examples
- Improve existing implementations
- Share your agent configurations
- Report issues or suggest improvements

## 📚 Resources

- **Tutorial Video**: [YouTube Tutorial](https://www.youtube.com/watch?v=G42J2MSKyc8)
- **CrewAI Documentation**: [Official Docs](https://docs.crewai.com/)
- **Codebasics Channel**: Educational content provider

## 📝 License

This project is created for educational purposes based on the Codebasics tutorial series.

## 🎉 Getting Started

1. Start with the basic email agent examples
2. Progress through the numbered tutorials
3. Experiment with the MarketingResearchCrew for real-world applications
4. Customize agents and tasks for your specific use cases

Happy learning with CrewAI and Agentic AI! 🤖✨
