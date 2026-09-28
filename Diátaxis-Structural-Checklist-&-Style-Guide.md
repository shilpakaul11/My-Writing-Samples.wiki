## 1. Tutorials (Learning-Oriented)
*Use this checklist for content meant to guide a complete beginner through their very first successful interaction with a tool or feature.*

### Core Intent & Tone
* **Learning-oriented:** Focuses entirely on building initial user confidence, familiarity, and a sense of achievement, not on solving an actual, complex workplace problem.
* **Authoritative & Directive:** Uses a confident, friendly, and prescriptive "trainer" tone (e.g., *"Open the terminal and run..."* rather than *"You might want to run..."*).
* **Zero Options:** Provides exactly **one linear path** to completion. Omit branching paths, advanced alternatives, or configuration variants entirely.

### Structural Requirements
* **Guaranteed Success:** Restricts the tutorial to a completely controlled, predictable environment so that any reader can reach the end without encountering errors.
* **Immediate Time-to-Value:** Starts the very first step immediately without long structural, philosophical, or architectural preambles.
* **No Deep Concepts:** Cuts conceptual explanations down to the absolute bare minimum required to complete the immediate step. 
* **Concrete Outcomes:** Ensures the reader builds or executes a real, tangible, and visible artifact (e.g., a "Hello World" app or a basic API response).

## 2. How-To Guides (Goal-Oriented)
*Use this checklist for practical recipes designed to help an intermediate or advanced user solve a specific, real-world task.*

### Core Intent & Tone
* **Goal-oriented:** Answers a specific question or solves a real-world problem (e.g., *"How to secure a webhook endpoint"*).
* **Practical & Action-Focused:** Maintains a direct, functional tone that assumes the reader is already working on a live project and just needs the steps.
* **Adaptable & Versatile:** Accounts for real-world variables, offering specific configuration choices or edge-case handling relevant to the task.

### Structural Requirements
* **Clear Prerequisites:** States the required starting state clearly, assuming the user already has basic proficiency and a running environment.
* **Actionable Titles:** Begins the title with an action verb, a gerund, or a functional phrase (e.g., *"Integrating X with Y"* or *"How to export data"*).
* **Result Verification:** Includes clear checkpoints showing the reader how to verify that each major step worked correctly before moving on.
* **Stripped of Theory:** Strips out conceptual sidebars and structural definitions entirely, leaving only the specific steps required for execution.

## 3. Reference Guides (Information-Oriented)
*Use this checklist for austere, highly organized data sheets that users consult briefly while actively coding or configuring.*

### Core Intent & Tone
* **Information-oriented:** Serves strictly to describe the mechanics, limits, inputs, and outputs of a system component.
* **Austere & Neutral:** Maintains a completely objective, dry, and professional tone that omits narrative prose, storytelling, or introductory fluff.
* **Highly Structural:** Organizes the layout with predictable, consistent visual formatting (tables, lists, dictionaries) so it can be scanned in seconds.

### Structural Requirements
* **Strict Data Consistency:** Forces every reference page of a specific type (e.g., API endpoints, CLI commands, configuration parameters) to follow the exact same structure and headings.
* **Exhaustive Scope:** Covers **100%** of the parameters, error codes, data types, and default values for that component.
* **Code/Data Layouts:** Isolates key information in tables or blocks, separating properties, types, requirements, and short descriptions cleanly.
* **Zero Instructional Steps:** Describes *what something is*, never *how to use it* in a multi-step workflow.

## 4. Explanation (Understanding-Oriented)
*Use this checklist for conceptual, discursive pieces that build the user’s broader mental model and answer the question "Why?".*

### Core Intent & Tone
* **Understanding-oriented:** Aims to illuminate concepts, explain design philosophy, or clarify architectural relationships.
* **Discursive & Explanatory:** Employs analogy, historical context, comparison, and structured arguments to help a user comprehend a complex topic.
* **Multi-Perspective:** Explores multiple angles, weighing pros and cons of different structural choices or operational models.

### Structural Requirements
* **High-Level Visuals:** Leverages architectural diagrams, flowcharts, or conceptual models to illustrate relationships between systems.
* **Context-Driven:** Explains historical motivations, system constraints, security implications, or underlying technology choices clearly.
* **Deep Definitions:** Defines core terminologies and semantic schemas that govern the entire product ecosystem.
* **Zero Code Execution Blocks:** Omits multi-step command sequences or copy-paste installation instructions entirely.


## Peer-Review Quick Matrix

When performing a doc audit or peer review, use this rapid-fire test to check if content has drifted across its boundaries:

| If the text contains... | ...and the page is a **Tutorial** | ...and the page is a **How-To** | ...and the page is a **Reference** | ...and the page is an **Explanation** |
| :--- | :--- | :--- | :--- | :--- |
| **"Alternatively, you could..."** | ❌ Remove it. |  Keep it (if task-relevant). | ❌ Remove it. |  Keep it (for comparison). |
| **Step-by-step commands** |  Keep it (one path). |  Keep it (task-focused). | ❌ Remove it. | ❌ Remove it. |
| **API Parameter tables** | ❌ Remove it. | ❌ Remove it. |  Keep it. | ❌ Remove it. |
| **Historical/Design choices** | ❌ Remove it. | ❌ Remove it. | ❌ Remove it. |  Keep it. |

.
├── .github/
│   ├── PULL_REQUEST_TEMPLATE/
│   │   └── docs-compliance.md       # Contains the Diátaxis markdown checklist
│   └── workflows/
│       └── docs-ci.yml              # Automated testing (linters, link checkers)
├── docs/
│   ├── tutorials/                   # 🎓 Learning-oriented (Linear, beginner paths)
│   │   ├── getting-started.md
│   │   └── build-your-first-app.md
│   ├── how-to/                      # 🛠️ Goal-oriented (Task-focused recipes)
│   │   ├── authentication/
│   │   │   └── configure-oauth2.md
│   │   ├── deployment/
│   │   │   └── deploy-to-production.md
│   │   └── manage-webhooks.md
│   ├── reference/                   # 📊 Information-oriented (Exhaustive, consistent specs)
│   │   ├── api/
│   │   │   └── openapi.yaml         # OpenAPI/Swagger specifications
│   │   ├── cli/
│   │   │   └── command-line-args.md
│   │   └── configuration-matrix.md
│   └── explanation/                 # 🧠 Understanding-oriented (Concepts, architecture)
│       ├── architecture/
│       │   ├── system-design.md
│       │   └── data-flow-diagrams.md
│       └── security-compliance.md
├── .markdownlint.json               # Rules enforcing markdown formatting consistency
├── mkdocs.yml                       # Or docusaurus.config.js / Hugo config.toml
├── CONTRIBUTING.md                  # Instructions for external/internal contributors
└── README.md                        # Documentation portal and onboarding overview
