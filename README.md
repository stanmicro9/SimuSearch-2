# SimuSearch
## Multi-Agent Scientific Research Simulator

A sophisticated multi-agent system for conducting scientific research simulations using LangChain and AI-powered agents. SimuSearch enables collaborative research workflows where specialized AI agents work together to generate hypotheses, design experiments, analyze results, and refine scientific understanding through iterative research cycles.

## 🚀 Features

### **Core Agents**
- **Theoretical Agent** - Generates scientific hypotheses, creates mathematical models, and refines theories based on experimental evidence
- **Experimental Agent** - Designs experiments, runs simulations, and collects empirical data to test theoretical predictions
- **Analysis Agent** - Performs statistical analysis, compares theoretical vs experimental results, and provides insights

### **Key Capabilities**
- **AI-Powered Research** - LangChain integration with Google Gemini for intelligent decision making
- **Multi-Agent Collaboration** - Structured communication protocol enabling coordinated research workflows
- **Workflow Automation** - LangGraph-based state management for complex research processes
- **Structured Data Handling** - Pydantic models for consistent data validation and serialization
- **Interactive CLI** - User-friendly command-line interface for research topic exploration
- **Confidence-Based Iteration** - Automated workflow termination based on research confidence thresholds

## 🏗️ Architecture

```
src/
├── agents/
│   ├── core/                    # Core research agents
│   │   ├── theoretical_agent.py     # Hypothesis generation & theory refinement
│   │   ├── experimental_agent.py    # Experiment design & simulation
│   │   ├── analysis_agent.py        # Data analysis & statistical evaluation
│   │   └── base_agent.py           # Base agent class with LangChain integration
│   └── __init__.py
├── communication/
│   └── protocol.py              # Inter-agent communication system
├── cli_interface.py             # Interactive command-line interface
├── workflow_graph.py            # LangGraph workflow orchestration
├── config.py                    # Configuration and API key management
└── __init__.py
```

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd SimuSearch
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   Create a `.env` file in the project root:
   ```bash
   GOOGLE_API_KEY="your-google-api-key-here"
   SERPAPI_API_KEY="your-serpapi-key-here"  # Optional for web search
   ```

## 🧪 Usage

### **Interactive CLI Interface**
```bash
python src/cli_interface.py
```
This launches an interactive session where you can:
- Enter research topics or questions
- Guide the multi-agent workflow
- Choose between experimental and analysis agents
- Monitor confidence levels and iteration progress

### **Automated Workflow Graph**
```bash
python src/workflow_graph.py
```
Runs the complete research workflow automatically:
1. Theoretical Agent generates initial hypothesis
2. Experimental Agent designs and runs experiments
3. Analysis Agent evaluates results
4. Process repeats until confidence threshold is reached

### **Programmatic Usage**
```python
from src.agents.core.theoretical_agent import TheoreticalAgent
from src.agents.core.experimental_agent import ExperimentalAgent
from src.agents.core.analysis_agent import AnalysisAgent
from langchain_google_genai import ChatGoogleGenerativeAI

# Initialize LLM and agents
llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")
theo_agent = TheoreticalAgent(llm)
exp_agent = ExperimentalAgent(llm)
analysis_agent = AnalysisAgent(llm)

# Generate hypothesis
hypothesis = theo_agent.generate_hypothesis("quantum entanglement", "focus on information transfer")

# Design experiment
experiment = exp_agent.design_experiment(hypothesis.statement)

# Analyze results
analysis = analysis_agent.analyze_data(experiment.summary)
```

## 🔬 Research Workflow Example

The system implements a complete scientific research cycle:

1. **Hypothesis Generation** - Theoretical Agent creates testable scientific hypotheses
2. **Experiment Design** - Experimental Agent plans methodology and simulation parameters
3. **Data Collection** - Automated simulation execution and result gathering
4. **Statistical Analysis** - Analysis Agent performs quantitative evaluation
5. **Theory Refinement** - Results feed back to improve theoretical understanding
6. **Confidence Assessment** - Automated evaluation of research quality and completeness

## 🎯 Technical Highlights

- **LangChain Integration** - Leverages LangChain 0.1.x ecosystem for robust agent framework
- **Google Gemini AI** - Utilizes Gemini 2.5 Flash for advanced reasoning capabilities
- **LangGraph Workflows** - State-based workflow management with conditional routing
- **Pydantic Validation** - Structured data models ensuring type safety and validation
- **Modular Architecture** - Extensible agent system supporting custom research domains

## 📚 Dependencies

- **LangChain Ecosystem** - Core agent framework and tool integration
- **Google Generative AI** - Advanced language model capabilities
- **Pydantic** - Data validation and serialization
- **NumPy** - Scientific computing and numerical analysis
- **Python-dotenv** - Environment variable management

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For questions, issues, or contributions, please:
- Open a GitHub issue for bug reports or feature requests
- Contact the maintainer for collaboration opportunities
- Check the documentation for usage examples and troubleshooting

---
