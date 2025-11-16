# CrewAI RAG Deep Dive - Developer Guide

## Project Overview

This repository demonstrates advanced Retrieval-Augmented Generation (RAG) patterns using CrewAI, a framework for orchestrating role-playing autonomous AI agents. The project showcases two primary use cases:

1. **PDF Analysis Pipeline**: Automated home inspection report analysis with email generation
2. **YouTube Channel Intelligence**: Multi-agent system for extracting and analyzing YouTube creator information

**Primary Goal**: Help developers understand and implement RAG techniques including scraping, embedding, querying vector databases, and creating custom tools.

---

## Repository Structure

```
crewai-rag-deep-dive/
├── 1_pdf/                              # PDF processing examples
│   ├── 1_crew.py                       # Basic PDF analysis crew
│   ├── 2_crew_custom_model_and_embeddings.py  # Custom LLM/embedder config
│   └── example_home_inspection.pdf     # Sample data
├── 2_youtube_and_web/                  # YouTube analysis system
│   ├── tools/                          # Custom CrewAI tools
│   │   ├── FetchLatestVideosFromYouTubeChannelTool.py
│   │   └── AddVideoToVectorDBTool.py
│   └── crew.py                         # Main YouTube analysis crew
├── pyproject.toml                      # Poetry dependencies
└── README.md                           # User documentation
```

---

## What's Been Implemented

### 1. PDF Processing System (`1_pdf/`)

**File**: `1_crew.py` (Basic Implementation)
- **Agents**:
  - `research_agent`: Searches PDFs using RAG to find relevant information
  - `professional_writer_agent`: Generates professional contractor emails
- **Tasks**:
  - `answer_customer_question_task`: Extracts answers from home inspection PDF
  - `write_email_task`: Creates contractor work orders based on findings
- **Tools**: `PDFSearchTool` from crewai-tools (uses embedchain under the hood)
- **Process**: Sequential execution

**File**: `2_crew_custom_model_and_embeddings.py` (Advanced)
- Same architecture as basic implementation
- **Custom Configuration**:
  - LLM: Claude 3 Haiku (via Anthropic)
  - Embedder: all-minilm (via Ollama)
- Demonstrates how to use different providers for LLM and embedding models

### 2. YouTube Channel Intelligence System (`2_youtube_and_web/`)

**Architecture**: 5-agent waterfall pipeline with fallback mechanisms

**Agents**:
1. `scrape_agent`: Fetches latest videos from YouTube channel (uses GPT-4o)
2. `vector_db_agent`: Adds video transcripts to vector database
3. `general_research_agent`: Analyzes vector DB to populate ContentCreatorInfo model
4. `follow_up_agent`: Fills missing data through creative RAG queries
5. `fallback_agent`: Web search fallback using FirecrawlSearchTool

**Tasks**:
1. `scrape_youtube_channel_task`: Fetch 5 latest videos via YouTube API
2. `process_videos_task`: Add videos to embedchain vector DB
3. `find_initial_information_task`: Extract creator info from transcripts
4. `follow_up_task`: Search for missing fields (email, LinkedIn, etc.)
5. `fallback_task`: Final web scraping for incomplete data

**Pydantic Output Model** (`ContentCreatorInfo`):
```python
- first_name, last_name
- main_topics_covered (List[str])
- bio
- email_address
- linkedin_url, has_linked_in
- x_url, has_twitter
- has_skool
```

### 3. Custom Tools

**FetchLatestVideosFromYouTubeChannelTool** (`2_youtube_and_web/tools/`)
- Uses YouTube Data API v3
- Converts channel handle to channel ID
- Fetches videos sorted by date
- Returns structured VideoInfo objects (ID, title, publish date, URL)

**AddVideoToVectorDBTool** (`2_youtube_and_web/tools/`)
- Wraps embedchain App for vector database operations
- Adds YouTube video transcripts to ChromaDB (default embedchain backend)
- Returns success/failure status

---

## Technology Stack

### Core Dependencies (from `pyproject.toml`)
- **Python**: 3.10.0 - 3.11 (not 3.12+)
- **CrewAI**: ^0.41.1 (agent orchestration framework)
- **crewai-tools**: ^0.4.26 (pre-built tools like PDFSearchTool, FirecrawlSearchTool)
- **embedchain**: ^0.1.116 (vector database abstraction, includes YouTube support)
- **langchain-anthropic**: ^0.1.20 (Claude model integration)
- **firecrawl-py**: ^0.0.20 (web scraping)
- **ollama**: ^0.2.1 (local LLM support)
- **python-dotenv**: 1.0.0 (environment variable management)

### External APIs Required
- **OpenAI API**: For GPT-4o model (YouTube agents)
- **YouTube Data API v3**: For fetching channel/video metadata
- **Anthropic API**: For Claude models (optional, in custom config)
- **Firecrawl API**: For web scraping (fallback agent)

---

## What Worked Well

### 1. Sequential Process Pattern
The waterfall approach (scrape → embed → query → fallback) creates a logical data flow that's easy to debug and understand.

### 2. Pydantic Output Models
Using `output_pydantic=ContentCreatorInfo` provides:
- Type safety for agent outputs
- Automatic validation
- Clear data contracts between tasks
- Structured data for downstream use

### 3. Custom Tool Development
The two YouTube tools demonstrate:
- Proper inheritance from `BaseTool`
- Clear input/output schemas using Pydantic
- Integration with external APIs (YouTube)
- Reusable components across crews

### 4. Flexible LLM/Embedder Configuration
`2_crew_custom_model_and_embeddings.py` shows how to:
- Mix providers (Anthropic LLM + Ollama embeddings)
- Configure embedchain for custom use cases
- Balance cost vs. performance (Claude Haiku is cheaper than GPT-4)

### 5. Fallback Mechanisms
Multi-stage search strategy:
- Primary: Vector DB queries (cheapest, fastest)
- Secondary: Rephrased vector queries (creative search)
- Tertiary: Web search (most expensive, highest coverage)

---

## Challenges & Lessons Learned

### 1. Dependency Management Issues
**Problem** (from git history):
- Initial `pyproject.toml` had local dependency issues
- Required fix commit: `4e69553 Fix local dependency issue`

**Solution**:
- Updated to use `--no-root` flag in installation: `poetry install --no-root`
- Ensures package isn't installed as editable

### 2. Installation Documentation
**Problem**:
- Users struggled with setup process
- Commit: `56db386 Update install instructions`

**Current Best Practice**:
```bash
poetry install --no-root
```

### 3. Version Compatibility
**Problem**:
- Python 3.12 compatibility issues with dependencies
- Some packages (likely embedchain or crewai-tools) don't support 3.12

**Solution**:
- Locked to Python `>=3.10.0,<3.12` in pyproject.toml

### 4. API Rate Limiting
**Mitigation** (in fallback_agent backstory):
> "If you hit a rate limit, sleep for the specified time then retry again."

Demonstrates awareness of real-world API constraints in agent prompts.

### 5. Information Extraction Accuracy
**Challenge**: Generic RAG queries often miss specific details like names/emails

**Solution** (from task descriptions):
- Agents instructed to search for common phrases:
  - Names: "my name is", "hey guys, it's"
  - Emails: "you can contact me at", "my email is"
- Multiple query reformulation passes
- Explicit instruction: "Do not make up any information"

---

## What's Next / Potential Improvements

### 1. Error Handling & Robustness
**Current Gap**: AddVideoToVectorDBTool catches exceptions but doesn't log details
```python
except Exception as e:
    return AddVideoToVectorDBOutput(success=False)  # Loses error context
```

**Improvement**:
- Add structured error messages to output model
- Implement retry logic for transient failures
- Log errors for debugging

### 2. Testing Infrastructure
**Current State**: No test files in repository

**Recommended Additions**:
- Unit tests for custom tools
- Mock YouTube API responses for testing
- Integration tests for crew workflows
- Example outputs for validation

### 3. Async/Parallel Processing
**Current Limitation**: Sequential process for all tasks

**Opportunity**:
- Process videos in parallel (5 videos → 5 concurrent embeddings)
- Use `Process.hierarchical` for agent delegation
- Implement task-level parallelism where agents don't depend on each other

### 4. Caching & Cost Optimization
**Potential Savings**:
- Cache YouTube API responses (avoid re-fetching same channel)
- Store vector DB between runs (currently rebuilds each time)
- Use cheaper models for simple tasks (e.g., GPT-4o-mini for scraping)

### 5. Enhanced Vector DB Configuration
**Current**: Default embedchain settings (ChromaDB, default embeddings)

**Improvements**:
- Expose collection name configuration
- Add vector DB persistence path
- Support multiple embedding models (compare quality)
- Implement hybrid search (vector + keyword)

### 6. User Experience
**Add**:
- Progress indicators for long-running tasks
- Intermediate result streaming
- Validation of inputs (YouTube handle format)
- Graceful handling of missing .env variables

### 7. Output Formatting
**Enhancement Ideas**:
- Export ContentCreatorInfo to JSON/CSV
- Generate markdown reports
- Create structured CRM-ready outputs

### 8. Monitoring & Observability
**Missing**:
- Token usage tracking per agent
- Task execution time metrics
- Success/failure rates for each agent
- Cost estimation tools

### 9. Memory & Context
**Advanced Feature**:
- Implement CrewAI memory features for multi-run learning
- Store successful query patterns for reuse
- Build knowledge base of creator profiles

### 10. Additional Use Cases
**Expand Project Scope**:
- Resume analysis tool (mentioned in README goals)
- Sales intelligence for customer research
- Internal documentation Q&A system
- Multi-PDF comparison workflows

---

## Development Workflow

### Setup
```bash
# Clone repository
git clone https://github.com/bhancockio/crewai-rag-deep-dive.git
cd crewai-rag-deep-dive

# Install dependencies
poetry install --no-root

# Configure environment
cp .env.example .env  # (create this template)
# Edit .env with API keys:
#   OPENAI_API_KEY=sk-...
#   YOUTUBE_API_KEY=AIza...
#   ANTHROPIC_API_KEY=sk-ant-...  # (optional)
#   FIRECRAWL_API_KEY=fc-...
```

### Running Examples

**PDF Analysis**:
```bash
cd 1_pdf
python 1_crew.py
# Input: "roofing section" or "electrical issues"
```

**YouTube Analysis**:
```bash
cd 2_youtube_and_web
python crew.py
# Input: "@channelhandle"
```

### Creating Custom Tools
See `2_youtube_and_web/tools/` for templates:
1. Inherit from `BaseTool`
2. Define Pydantic input/output schemas
3. Implement `_run()` method
4. Register with agents via `tools=[...]`

---

## Key Files Reference

| File | Purpose | Key Features |
|------|---------|-------------|
| `1_pdf/1_crew.py` | Basic PDF RAG demo | PDFSearchTool, sequential agents |
| `1_pdf/2_crew_custom_model_and_embeddings.py` | Custom model config | Claude + Ollama integration |
| `2_youtube_and_web/crew.py` | YouTube intelligence | 5-agent pipeline, Pydantic outputs |
| `tools/FetchLatestVideosFromYouTubeChannelTool.py` | YouTube API wrapper | Channel search, video listing |
| `tools/AddVideoToVectorDBTool.py` | Vector DB integration | Embedchain wrapper for YouTube |

---

## Agent Patterns Demonstrated

### 1. Research-Writer Pattern (`1_pdf/`)
- Separation of concerns: research vs. communication
- Sequential dependency (writer needs researcher's findings)

### 2. Pipeline Pattern (`2_youtube_and_web/`)
- Data collection → Processing → Analysis → Refinement → Fallback
- Each stage builds on previous outputs

### 3. Fallback Pattern
- Primary tool (RagTool) → Secondary tool (FirecrawlSearchTool)
- Graceful degradation when vector DB lacks info

### 4. Output Validation Pattern
- Pydantic models enforce data quality
- Explicit "don't hallucinate" instructions in prompts
- Multiple agents verify same data

---

## Recent Changes (Git History)

1. **a17d88e**: Fixed issues based on feedback (latest)
2. **56db386**: Updated installation instructions
3. **4e69553**: Resolved local dependency issue in pyproject.toml
4. **0cfd8f6**: Final cleanup for YouTube functionality
5. **35e4e25**: Added custom embedding/LLM support, updated README
6. **16217f0**: Initial commit

---

## Configuration Notes

### YouTube API Setup
1. Enable YouTube Data API v3 in Google Cloud Console
2. Create API credentials (API Key)
3. Add to `.env` as `YOUTUBE_API_KEY`
4. Note: API has daily quota limits (10,000 units/day default)

### Vector Database
- **Default Backend**: ChromaDB (via embedchain)
- **Storage Location**: `./db/` (gitignored)
- **Embeddings**: Default OpenAI embeddings (or custom via config)
- **Persistence**: Rebuilt on each run unless configured otherwise

### Model Costs (Approximate)
- GPT-4o: $2.50/$10.00 per 1M tokens (input/output)
- Claude 3 Haiku: $0.25/$1.25 per 1M tokens
- Ollama (local): Free, but requires local setup

---

## Common Issues & Troubleshooting

### "No module named 'crewai'"
**Solution**: Run `poetry install --no-root`

### "YouTube API quota exceeded"
**Solution**:
- Wait 24 hours for quota reset
- Create new Google Cloud project with fresh quota
- Reduce `max_results` in FetchLatestVideosFromYouTubeChannelTool

### "OPENAI_API_KEY not found"
**Solution**: Create `.env` file with API keys in project subdirectories

### Vector DB not persisting
**Issue**: embedchain creates new DB each run
**Workaround**: Configure embedchain with persistent path:
```python
config = {
    "vectordb": {
        "provider": "chroma",
        "config": {"dir": "./persistent_db"}
    }
}
```

### Python version errors
**Solution**: Use Python 3.10 or 3.11 (not 3.12+)

---

## Contributing Guidelines

### Code Style
- Uses Ruff for linting (config in pyproject.toml)
- Uses Pyright for type checking
- Exclude `.cache` directories

### Adding New Examples
1. Create new directory: `3_your_use_case/`
2. Follow existing patterns (agents, tasks, crew structure)
3. Update README.md with new example
4. Add dependencies to pyproject.toml if needed

### Custom Tools
- Place in `tools/` directory
- Include type hints (Pydantic models)
- Add docstrings
- Create `__init__.py` for proper imports

---

## License
MIT License - See LICENSE file

## Author
Brandon Hancock (@bhancockio)
Contact: brandon@brandonhancock.io

---

## Additional Resources

- [CrewAI Documentation](https://docs.crewai.com/)
- [Embedchain Documentation](https://docs.embedchain.ai/)
- [YouTube Data API v3](https://developers.google.com/youtube/v3)
- [Pydantic Documentation](https://docs.pydantic.dev/)

---

**Last Updated**: 2025-11-16 (via Claude Code automation)
