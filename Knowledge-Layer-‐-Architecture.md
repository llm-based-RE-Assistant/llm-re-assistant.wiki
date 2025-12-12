#### 1. Graph Database (Neo4j) - DP2
**Purpose:** Store requirements as knowledge graph for large projects

**Schema:**
```
Nodes:
- Requirement (id, text, type, confidence, timestamp)
- Entity (name, type)  // e.g., "User", "System", "Database"
- Stakeholder (name, role)

Relationships:
- DEPENDS_ON (req1 → req2)
- CONFLICTS_WITH (req1 ↔ req2)
- MENTIONED_IN (entity → requirement)
- ELICITED_BY (requirement → stakeholder)
- RELATED_TO (req1 ↔ req2, similarity_score)
```

**Query Examples:**
```cypher
// Find all requirements related to "authentication"
MATCH (r:Requirement)-[rel:RELATED_TO]-(r2:Requirement)
WHERE r.text CONTAINS "authentication"
RETURN r2
ORDER BY rel.similarity_score DESC
LIMIT 10

// Find conflicting requirements
MATCH (r1:Requirement)-[:CONFLICTS_WITH]-(r2:Requirement)
RETURN r1, r2

// Find requirements from specific stakeholder
MATCH (s:Stakeholder {name: "Security Lead"})-[:ELICITED_BY]-(r:Requirement)
RETURN r
```
**Population Strategy:**

* Build graph incrementally as requirements are elicited
* Use BERT embeddings for semantic similarity (Paper [27] approach)
* Update relationships after each validation cycle

---
#### 2. Ontology Rules Engine - DP4
**Purpose:** Discover missing requirements systematically
**Rule Categories:**
**A. 4W Rules (Paper [31]):**
```python
class FourWAnalyzer:
    def discover_missing_requirements(self, requirement):
        """
        Generate questions to discover missing details
        """
        questions = []
        
        # WHO
        if not self.has_actor(requirement):
            questions.append(f"WHO can perform this action?")
        
        # WHAT
        if not self.has_action(requirement):
            questions.append(f"WHAT specific action is performed?")
        
        # WHEN
        if not self.has_temporal_constraint(requirement):
            questions.append(f"WHEN can this action be performed?")
        
        # WHERE
        if not self.has_location_constraint(requirement):
            questions.append(f"WHERE does this action occur?")
        
        return questions
```
**B. Complementary Rules:**
```python
COMPLEMENTARY_PAIRS = {
    "login": "logout",
    "create": "delete",
    "upload": "download",
    "deposit": "withdraw",
    "encrypt": "decrypt",
    "backup": "restore"
}

def suggest_complementary_requirements(existing_requirements):
    """
    Suggest missing complementary operations
    """
    suggestions = []
    for req in existing_requirements:
        for action, complement in COMPLEMENTARY_PAIRS.items():
            if action in req.lower() and complement not in existing_requirements:
                suggestions.append(f"Consider adding: {complement} functionality")
    return suggestions
```
**C. CRUD Completeness Rules:**
```python
def check_crud_completeness(entity, requirements):
    """
    Ensure all CRUD operations are covered
    """
    operations = {"create": False, "read": False, "update": False, "delete": False}
    
    for req in requirements:
        if entity in req:
            if "create" in req or "add" in req:
                operations["create"] = True
            if "view" in req or "read" in req or "display" in req:
                operations["read"] = True
            if "update" in req or "edit" in req or "modify" in req:
                operations["update"] = True
            if "delete" in req or "remove" in req:
                operations["delete"] = True
    
    missing = [op for op, exists in operations.items() if not exists]
    return missing
```
**D. Domain-Specific Rules:**
```python
DOMAIN_RULES = {
    "financial_system": [
        "audit_trail",
        "data_encryption",
        "regulatory_compliance",
        "transaction_logging"
    ],
    "healthcare_system": [
        "hipaa_compliance",
        "patient_privacy",
        "data_backup",
        "access_control"
    ],
    "e_commerce": [
        "payment_gateway",
        "order_tracking",
        "inventory_management",
        "return_policy"
    ]
}

def suggest_domain_requirements(domain, existing_requirements):
    """
    Suggest missing domain-specific requirements
    """
    required = DOMAIN_RULES.get(domain, [])
    existing_text = " ".join([r.lower() for r in existing_requirements])
    
    suggestions = []
    for required_aspect in required:
        if required_aspect.replace("_", " ") not in existing_text:
            suggestions.append(f"Consider adding: {required_aspect}")
    
    return suggestions
```
---
#### 3. Template Library
**Purpose:** Store IEEE-830, Volere templates and prompt patterns
**Templates:**

* IEEE-830 SRS structure
* Volere requirement shell template
* Use case templates
* User story templates

**Prompt Pattern Library (DP7):**
```python
PROMPT_PATTERNS = {
    "cot_elicitation": """
        Think step-by-step about what information is needed:
        1. What is the user trying to accomplish?
        2. What are the core entities involved?
        3. What constraints or conditions exist?
        4. What edge cases could occur?
        
        Based on this analysis, ask the MOST important follow-up question.
        
        Context: {context}
        Current requirement: {requirement}
    """,
    
    "tot_validation": """
        Analyze this requirement from 3 perspectives:
        
        Agent 1 (Completeness Expert):
        - Are all necessary details present (who, what, when, where)?
        - What information is missing?
        
        Agent 2 (Consistency Expert):
        - Does this conflict with existing requirements?
        - Are there logical contradictions?
        
        Agent 3 (Clarity Expert):
        - Is the wording unambiguous?
        - Are there vague terms that need clarification?
        
        After independent analysis, synthesize findings and provide:
        - Overall quality score (0-1)
        - List of issues found
        - Suggestions for improvement
        
        Requirement: {requirement}
        Related requirements: {context}
    """,
    
    "few_shot_generation": """
        Here are examples of high-quality requirements in the {domain} domain:
        
        Example 1: {example1}
        Example 2: {example2}
        Example 3: {example3}
        
        Now generate a requirement for: {user_input}
        Match the style, specificity, and structure of the examples.
    """
}
```
