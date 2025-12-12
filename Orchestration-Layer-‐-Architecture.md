**Purpose:** Intelligent task routing, context management, cost optimization
### Key Components:
**1. Task Router (DP1)**
```python
def route_task(task_type, quality_requirement, budget_constraint):
    """
    Route task to optimal model based on decision tree framework
    """
    if task_type == "elicitation":
        if quality_requirement == "high":
            return "gpt-4"  # Paper [2]
        else:
            return "gpt-3.5"  # Paper [13]
    
    elif task_type == "verification":
        if is_safety_critical():
            return "llama3_iti"  # Paper [3] - 100% precision
        else:
            return "llama3_smt"  # Paper [5] - 95% accuracy
    
    elif task_type == "srs_generation":
        if num_requirements > 50:
            return "gpt4o_graphrag"  # Paper [26]
        else:
            return "gpt-3.5"  # Paper [28]
    
    # ... (full decision tree)
```
**2. Context Manager (DP2)**

```python
class ContextManager:
    def __init__(self):
        self.conversation_history = []
        self.requirement_graph = None  # Neo4j connection
        self.threshold = 50  # Switch to Graph-RAG at 50 req
    
    def get_context(self, current_query):
        """
        Return relevant context based on project size
        """
        num_requirements = len(self.get_all_requirements())
        
        if num_requirements < 20:
            # Full context fits in window
            return self.conversation_history
        
        elif num_requirements < 50:
            # Sliding window + summary
            recent = self.conversation_history[-10:]
            summary = self.generate_summary()
            return recent + [summary]
        
        else:
            # Graph-RAG (DP2)
            relevant_nodes = self.query_graph(current_query, top_k=10)
            return self.construct_context(relevant_nodes)
    
    def query_graph(self, query, top_k=10):
        """
        Paper [26] approach: Semantic similarity search in graph
        """
        query_embedding = self.embed(query)
        # Find top-K similar requirement nodes
        similar_nodes = self.requirement_graph.similarity_search(
            query_embedding, 
            k=top_k
        )
        return similar_nodes
```
**3. Cost Tracker**
```python
class CostTracker:
    def __init__(self):
        self.model_costs = {
            "gpt-4": 0.03,  # per 1K tokens
            "gpt-4o": 0.015,
            "gpt-3.5": 0.002,
            "llama-3": 0.0,  # local
            "bert": 0.0  # local
        }
        self.token_usage = {}
    
    def estimate_cost(self, task, num_requirements):
        """
        Predict cost before execution
        """
        if task == "elicitation":
            # GPT-4, ~500 tokens per requirement
            return num_requirements * 0.5 * 0.03
        
        elif task == "srs_generation":
            if num_requirements > 50:
                # Graph-RAG reduces tokens by 96%
                baseline = num_requirements * 500 * 0.015
                optimized = baseline * 0.04  # 96% reduction
                return optimized
            else:
                return num_requirements * 300 * 0.002  # GPT-3.5
        
        # ... (full cost model)
    
    def get_project_cost(self):
        """
        Return total cost for current project
        """
        return sum(self.token_usage.values())
```