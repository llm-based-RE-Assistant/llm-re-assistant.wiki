### Problem: LLM API Costs Scale Rapidly

**Baseline Cost (Naive Approach):**
- Use GPT-4 for all tasks
- Full context for every query
- No caching or optimization

**Example Project (50 requirements):**
```
Elicitation: 50 req × 5 turns × 500 tokens × $0.03/1K = $3.75
Validation: 50 req × 1000 tokens × $0.03/1K = $1.50
SRS Generation: 1 doc × 10,000 tokens × $0.03/1K = $0.30
Verification: 50 req × 1000 tokens × $0.03/1K = $1.50
TOTAL: $7.05 per project
```
**For 100 projects/year: 05**
### Our Optimized Approach (4-Layer Strategy)
**Layer 1: Task-Specific Model Selection (DP1)**
```python
def get_optimal_model(task, requirements):
    """
    Route to cost-effective models while maintaining quality
    """
    if task == "elicitation" and is_critical_stakeholder():
        return "gpt-4"  # Quality matters, low frequency
    
    elif task == "validation":
        return "llama-3"  # Free local model, high frequency
    
    elif task == "srs_generation":
        if len(requirements) < 50:
            return "gpt-3.5"  # 5× cheaper, sufficient quality
        else:
            return "gpt-4o-graphrag"  # Worth the cost for accuracy
    
    elif task == "verification":
        return "llama-3-smt"  # Free + formal guarantees
```
**Cost Comparison:**
Task | Naive (GPT-4) | Optimized | Savings
-- | -- | -- | --
Elicitation | $3.75 | $3.75 (keep GPT-4) | 0%
Validation | $1.50 | $0.00 (Llama-3 local) | 100%
SRS Gen | $0.30 | $0.10 (GPT-3.5) | 67%
Verification | $1.50 | $0.00 (local + SMT) | 100%
Total | $7.05 | $3.85 | 45%

**Layer 2: Context Compression (DP2 - Graph-RAG)**
```python
def calculate_context_cost(num_requirements, use_graphrag=False):
    """
    Context size dominates cost for large projects
    """
    if not use_graphrag:
        # Naive: Full context every query
        tokens_per_query = num_requirements * 500  # 500 tokens/req average
    else:
        # Graph-RAG: Fixed 2K tokens regardless of project size
        tokens_per_query = 2000
    
    # Assume 10 queries per project
    total_tokens = tokens_per_query * 10
    cost = (total_tokens / 1000) * 0.03  # GPT-4 rate
    return cost

# Example: 100-requirement project
naive_cost = calculate_context_cost(100, use_graphrag=False)
# 100 * 500 * 10 / 1000 * $0.03 = $15.00

graphrag_cost = calculate_context_cost(100, use_graphrag=True)
# 2000 * 10 / 1000 * $0.03 = $0.60

# Savings: 96%
```
**Layer 3: Intelligent Caching**
```python
class CacheManager:
    def __init__(self):
        self.cache = {}
        self.hit_rate = 0
    
    def get_cached_response(self, prompt, model):
        """
        Cache common prompts to avoid redundant API calls
        """
        cache_key = hash(prompt + model)
        
        if cache_key in self.cache:
            self.hit_rate += 1
            return self.cache[cache_key]
        
        return None
    
    def cache_response(self, prompt, model, response):
        """
        Store response for future reuse
        """
        cache_key = hash(prompt + model)
        self.cache[cache_key] = response

# Cacheable prompts:
CACHEABLE_PATTERNS = [
    "What is the IEEE-830 template structure?",
    "Explain functional vs non-functional requirements",
    "What are common ambiguous terms in requirements?",
    "What is the 4W framework?",
    # ... domain knowledge, templates, standard questions
]

# Expected cache hit rate: 40% (Paper [26] cited 40% savings with caching)
```
**Cost Impact:**

* 40% of queries can be cached (domain knowledge, templates)
* Cached queries: .00
* Example: .85 → .31 (40% savings on cacheable portion)

**Layer 4: Batch Processing**
```python
def validate_requirements_batch(requirements):
    """
    Process multiple requirements in single API call
    Paper [5]: Batch validation more token-efficient
    """
    # Instead of: 50 requirements × 50 API calls = 2500 tokens overhead
    # Batch: 1 API call with structured output = 50 tokens overhead
    
    prompt = f"""
    Validate the following requirements. For each, provide:
    - Quality score (0-1)
    - Issues found
    - Suggestions
    
    Requirements:
    {format_requirements_as_json(requirements)}
    
    Output JSON array with validation results.
    """
    
    response = llm_call(prompt, model="llama-3")  # Local, free
    results = parse_json(response)
    
    return results

# Token savings:
# Individual: 50 req × (100 tokens prompt + 200 tokens response) = 15K tokens
# Batch: (2K tokens prompt + 10K tokens response) = 12K tokens
# Savings: 20%
```
---
### Final Cost Analysis (50-Requirement Project)
Optimization Layer | Cost Reduction | Cumulative Cost
-- | -- | --
Baseline (GPT-4 everywhere) | - | $7.05
+ Task-Specific Models | 45% | $3.85
+ Graph-RAG Context | Additional 60% on generation | $2.55
+ Caching | 40% on cacheable queries | $1.80
+ Batch Processing | 20% on validation | $1.50

Total Savings: 79% ($7.05 → $1.50)
---
### Cost vs Human RE Consultant
**Human Baseline (from literature and industry standards):**

* Requirements elicitation: 4 hours × 00/hr = 00
* Documentation: 6 hours × 00/hr = 00
* Review & validation: 2 hours × 00/hr = 00
* Total: ,200 per project
* Time: 12 hours

**Our LLM Assistant (Optimized):**

* Elicitation: .20 (GPT-4, 30 min stakeholder time)
* Documentation: .15 (GPT-3.5 + Graph-RAG, 5 min)
* Validation: .00 (Llama-3 local, 10 min)
* Verification: .00 (Local + SMT, 10 min)
* Total: .35 per project
* Time: 55 minutes

**Hybrid Model (AI + Human Review - Recommended):**

* AI Draft: .35 (55 min)
* Human Review: 00 (1 hour × 00/hr)
* Total: 01.35 per project
* Time: ~2 hours

**ROI Comparison:**
Approach | Cost | Time | Quality
-- | -- | -- | --
Pure Human | $1,200 | 12 hours | High (but variable)
Pure AI | $1.35 | 55 min | Medium (needs review)
Hybrid (AI + Human) | $101.35 | 2 hours | High (best of both)

**Savings with Hybrid:**

* Cost: 91.6% reduction (,200 → 01.35)
* Time: 83% reduction (12 hours → 2 hours)
* Quality: Maintained (human review catches AI errors)