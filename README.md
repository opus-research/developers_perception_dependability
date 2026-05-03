## Developers’ Perceptions of Automated Detection and Resolution of Software Dependability Issues

### Abstract

As software systems grow in size and complexity, ensuring their dependability becomes a challenging task. Attributes such as reliability, security, integrity, and maintainability are essential for system quality; however, developers often struggle to address related issues efficiently. Large Language Models (LLMs) have shown promise in automating tasks like code generation, but their effectiveness in automatically detecting and addressing dependability issues in industrial settings remains uncertain. It is also unclear how professional developers perceive these fixes. In this paper, we introduce a multi-agent LLM pipeline that automatically identifies and fixes dependability issues. The pipeline is composed of four distinct stages, each handled by an agent responsible for detection, validation, fixing, and judgment. To evaluate the approach, we conducted a study with 8 experienced developers who reviewed 40 fixes generated for 3 closed-source industrial Python systems currently in production. The results show a strong agreement on the relevance of the detected issues, with an average rating of 4.47 out of 5, and general satisfaction with the proposed fixes, which received an average score of 4.35. A qualitative analysis of developer feedback revealed that the pipeline is particularly effective in addressing problems related to integrity, reliability, and maintainability. However, we also observed differences in developers' evaluations of issue relevance and the criteria for approval during a code review, reflecting the inherently subjective nature of dependability assessment in industrial settings. These results suggest that our pipeline show valuable potential in automatically identifying and repairing  dependability issues, while reinforcing that developer involvement remains essential to resolve such subjective disagreements.

### Agents Pipeline
We designed and implemented a multi-agent pipeline that takes the path to a software repository as input and automatically analyzes it to detect and propose solutions for issues that may compromise software dependability. 

<img src="figures/pipeline.png"
     alt="Agents Pipeline"
     style="max-width: 70%; height: auto; display: block; margin: 0 auto;">

The proposed pipeline, consists of four interconnected agents, each relying on the output of the previous one. The agent identifies potential dependability issues in the source files. The second agent then validates these detected issues, filtering out false positives and unnecessary noise. Notably, we employed models from different companies for detection/validation and fix/judgment in an effort to mitigate bias. The third agent generates fixes in the target code. Finally, the last agent evaluates whether the proposed solutions effectively address the identified issues.

The next sections, describe full prompts applied by each agent.

---

#### 🔍 Issue Detector

```text
ROLE
You are senior Python developer specialized in building highly dependable systems. Perform the TASK using the CONTEXT provided:

TASK 
Perform a thorough code review of the code file below, focused on detecting **dependability** issues — i.e., problems that SIGNIFICANTLY affect one or more of:

- reliability (consistent correct behavior)
- availability (system readiness)
- safety (preventing harmful consequences)
- confidentiality (avoiding unauthorized access)
- integrity (ensuring data correctness)
- maintainability (ease of fixing/evolving)

Prefer concrete findings over vague style nits. If uncertain, do not hallucinate.

FILE
File name: ```[filename]```
Code content: ```[filedata]```

OUTPUT
For each issue you find, output a JSON object with these fields:

1. title: Short summary of the issue.
2. location: the file where the issue occurs, ex: filename.py.
3. code: (Read all the code and) Provide the FULL METHOD where the problem happens in a Markdown format.
4. issue: Description of the dependability issue.
5. impact: Possible consequences of the issue.
6. label: bug, enhancement, docs, refactor, test ...

EXAMPLE
{
  "title": "Handle missing config file",
  "location": "config_loader.py",
  "code": "`def update_data(id: int, new_value: float, storage: dict) -> None:\n
              if not (0 <= new_value <= 100):\n
                  raise ValueError(f\"Invalid id value: {new_value}\")\n\n
              # Update the storage\n
              if id in storage:\n
                  storage[id].append(new_value)\n
              else:\n
                  storage[id] = [new_value]`",
  "issue": "No exception handling if config file is absent.",
  "impact": "Application will crash with FileNotFoundError.",
  "label": "bug"
}

CONTEXT: [Automatically inserted by RAG]

```

#### ✅ Issue Validator


``` text
ROLE
You are a senior Python developer specialized in building highly dependable systems.

TASK
Thinking step by step, critically evaluate whether a reported issue truly qualifies as a DEPENDABILITY issue.

Dependability issues are problems that significantly affect one or more of the following:
- reliability (consistent correct behavior)
- availability (system readiness)
- safety (preventing harmful consequences)
- confidentiality (avoiding unauthorized access)
- integrity (ensuring data correctness)
- maintainability (ease of fixing/evolving)

Reported Issue:
Title: [title]
Location: [location]
Code: [code]
Issue Description: [issue]
Impact: [impact]

Based on the above, do you confirm this is a VALID and SIGNIFICANT dependability issue?

- Reject issues such as code style
- Reject TRIVIAL optimizations
- Reject changes with NEGLEGIBLE impact that do not compromise the system's dependability
- If uncertain, do not hallucinate

OUTPUT
Please, write exactly one paragraph that summarizes your rationale.  
At the end, you MUST output a json containing only two fields: 'description' and 'classification'.

EXAMPLE
{
  "description": "Paragraph justifying here ...", 
  "classification": "Confirm/Reject"
}
```

#### 🛠️ Code Fixer

``` text
ROLE
You are senior Python developer specialized in building highly dependable systems.

TASK        
Thinking critically step by step, evaluate the provided dependability issue and then exploring the context fix the code.  

Title: [title]
Issue Description: [description]
Code: [code]

OUTPUT  
Output a json containing only two fields: 'description' and 'fixed_code'.  

EXAMPLE  
{
    "description": "The soft delete implementation does not prevent access to deleted records. Users may still query these records unless explicitly filtered out",
    "fixed_code": "def get_queryset(self):\n    return super().get_queryset().filter(deleted_at__isnull=True).exclude(deleted_at__isnull=False)"
}

CONTEXT: [Automatically inserted by RAG]
``` 

#### 🧪 Code Judge

```text
ROLE  
You are a senior Python developer specialized in building highly dependable systems.

TASK  
Thinking step by step, critically evaluate whether a reported issue was fixed.

Dependability issues are problems that significantly affect one or more of the following:
- reliability (consistent correct behavior)  
- availability (system readiness)  
- safety (preventing harmful consequences)  
- confidentiality (avoiding unauthorized access)  
- integrity (ensuring data correctness)  
- maintainability (ease of fixing/evolving)  

Reported Issue:

- Title: [title]  
- Location: [location]  
- Code:  [code]
- Issue Description: [description]  
- Impact: [impact]  
- Solution: [proposed solution]  

Based on the above, do you confirm this issue was COMPLETELY fixed? If uncertain, do not hallucinate.

OUTPUT  
Please, write exactly one paragraph that summarizes your rationale. At the end, you MUST output a json containing only two fields: 'description' and 'classification'.

EXAMPLE  
{
  "description": "Paragraph justifying here ...", 
  "classification": "Confirm/Reject"
}
``` 

### **Reproducibility**

**To allow reproducibility, we made available a .ipynb file with the full script to run the experiments locally. Instructions and requirements are detailed in the file.** 

- [Full Pipeline](full_pipeline.ipynb) 

### Data Collection 
This study focuses on three production-level Python systems developed by a Brazilian research and development institute, each serving distinct public sector applications. The selected systems—denoted as $S_1$, $S_2$, and $S_3$—are RESTful APIs supporting tools for industrial process control, government-integrated process improvement, and conversational agent platforms.

From a corpus of 285 source files, we employed stratified random sampling to select 129 files (approximately 45% of the total) for dependability analysis. Sampling was guided by a 95% confidence level to ensure statistical validity across systems of varying sizes. Our multi-agent pipeline was then applied to the sampled files, resulting in the identification and validation of 149 distinct dependability issues, each accompanied by a proposed solution.

For each issue, the pipeline generated a structured artifact containing detailed metadata, including its location, affected code segment, issue description, potential impact, proposed fix, and classification outcomes from both validation and judgment stages. These records provide a comprehensive basis for assessing the pipeline’s effectiveness and for generating actionable remediation suggestions.

To support manual evaluation, we selected a stratified subset of 40 issues (≈27%) for expert review by developers familiar with the respective systems. This subset was designed to balance diversity and coverage while maintaining a manageable validation workload.

<img src="figures/design.png"
     alt="Study Design"
     style="max-width: 70%; height: auto; display: block; margin: 0 auto;">


### Artifacts
The spreadsheet below contains the complete dataset of validated issues, including the corresponding classification codes, developer ratings, and qualitative feedback. Due to the closed-source nature of the analyzed systems, we have omitted sensitive details and full code excerpts to preserve confidentiality.

- [Data Analysis Public](data_analysis_public.pdf)



