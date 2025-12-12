**Problem Statement**
Standard LLM context windows (8K-128K tokens) become inefficient for large projects:

* 100 requirements × 500 tokens/req = 50K tokens per interaction
* High API costs
* Context overflow for models with limited windows
* Difficulty maintaining coherence across all requirements

**Solution:** Adaptive Context Management
**Strategy 1: Small Projects (<20 requirements)**
```python
def get_context_small_project(conversation_history):
    """
    Full context fits comfortably in window
    """
    return {
        "all_requirements": get_all_requirements(),
        "conversation_history": conversation_history,
        "project_metadata": get_project_metadata()
    }
    # Token estimate: ~10K tokens
```
**Strategy 2: Medium Projects (20-50 requirements)**
```python
def get_context_medium_project(conversation_history, current_query):
    """
    Sliding window + summarization
    """
    # Keep last 10 conversation turns
    recent_context = conversation_history[-10:]
    
    # Generate summary of earlier conversations
    earlier_summary = summarize_conversation(conversation_history[:-10])
    
    # Get requirements related to current query
    relevant_requirements = semantic_search(
        query=current_query, 
        all_requirements=get_all_requirements(),
        top_k=15
    )
    
    return {
        "recent_context": recent_context,
        "earlier_summary": earlier_summary,
        "relevant_requirements": relevant_requirements
    }
    # Token estimate: ~15K tokens
```
**Strategy 3: Large Projects (>50 requirements) - Graph-RAG (Paper [26])**
```python
def get_context_large_project(current_query, requirement_graph):
    """
    Graph-based retrieval for scalability
    Paper [26]: 96% token reduction, maintains 85-95% accuracy
    """
    # 1. Embed current query
    query_embedding = embed_text(current_query)
    
    # 2. Find semantically similar requirements (nodes in graph)
    similar_nodes = requirement_graph.similarity_search(
        query_embedding,
        top_k=10
    )
    
    # 3. Expand to include connected nodes (dependencies, conflicts)
    subgraph = requirement_graph.get_subgraph(
        center_nodes=similar_nodes,
        max_depth=2  # Include 2-hop neighbors
    )
    
    # 4. Rank nodes by relevance
    ranked_nodes = rank_by_relevance(subgraph, query_embedding)
    
    # 5. Construct context from top nodes
    context_requirements = [node.text for node in ranked_nodes[:10]]
    
    # 6. Add metadata (relationships between requirements)
    relationships = get_relationships(ranked_nodes)
    
    return {
        "relevant_requirements": context_requirements,
        "relationships": relationships,  # e.g., "REQ_005 depends on REQ_003"
        "query": current_query
    }
    # Token estimate: ~2K tokens (regardless of total project size!)
```
---
#### Graph-RAG Implementation Details
**Step 1: Build Knowledge Graph**
```python
def build_requirement_graph(requirements):
    """
    Construct graph as requirements are elicited
    """
    graph = Neo4jGraph()
    
    for req in requirements:
        # Create requirement node
        req_node = graph.create_node(
            label="Requirement",
            properties={
                "id": req.id,
                "text": req.text,
                "type": req.type,  # functional, non-functional
                "confidence": req.confidence_score,
                "timestamp": req.created_at
            }
        )
        
        # Extract entities (User, System, Database, etc.)
        entities = extract_entities(req.text)
        for entity in entities:
            entity_node = graph.get_or_create_node("Entity", name=entity)
            graph.create_relationship(req_node, "MENTIONS", entity_node)
        
        # Detect relationships with existing requirements
        for existing_req in requirements[:-1]:  # All except current
            similarity = calculate_similarity(req.text, existing_req.text)
            if similarity > 0.7:
                graph.create_relationship(
                    req_node, "RELATED_TO", existing_req.node,
                    properties={"similarity": similarity}
                )
            
            # Detect dependencies (keywords: "depends on", "requires", "after")
            if detects_dependency(req.text, existing_req.text):
                graph.create_relationship(req_node, "DEPENDS_ON", existing_req.node)
            
            # Detect conflicts (contradictions, opposite constraints)
            if detects_conflict(req.text, existing_req.text):
                graph.create_relationship(req_node, "CONFLICTS_WITH", existing_req.node)
    
    return graph
```
**Step 2: Semantic Search in Graph**
```python
def semantic_search_graph(query, graph, top_k=10):
    """
    Find most relevant requirements using embeddings
    Paper [27]: BERT embeddings for traceability
    """
    # Embed query
    query_embedding = bert_embed(query)
    
    # Get all requirement nodes with their embeddings
    all_requirements = graph.get_all_nodes(label="Requirement")
    
    # Calculate cosine similarity
    similarities = []
    for req_node in all_requirements:
        req_embedding = bert_embed(req_node.properties["text"])
        similarity = cosine_similarity(query_embedding, req_embedding)
        similarities.append((req_node, similarity))
    
    # Sort by similarity and return top-K
    similarities.sort(key=lambda x: x[1], reverse=True)
    return [node for node, sim in similarities[:top_k]]
```
**Step 3: Subgraph Extraction**
```python
def extract_subgraph(center_nodes, graph, max_depth=2):
    """
    Get connected requirements (dependencies, conflicts, related)
    """
    subgraph_nodes = set(center_nodes)
    
    for depth in range(max_depth):
        new_nodes = set()
        for node in subgraph_nodes:
            # Get all neighbors (via any relationship)
            neighbors = graph.get_neighbors(node)
            new_nodes.update(neighbors)
        subgraph_nodes.update(new_nodes)
    
    return subgraph_nodes
```
