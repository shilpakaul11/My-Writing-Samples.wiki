#### 🎓 1. Tutorials (Learning-Oriented)
*Use this checklist for content meant to guide a complete beginner through their very first successful interaction with a tool or feature.*

##### Core Intent & Tone
- [ ] **Learning-oriented:** Focuses entirely on building initial user confidence, familiarity, and a sense of achievement, not on solving an actual, complex workplace problem.
- [ ] **Authoritative & Directive:** Uses a confident, friendly, and prescriptive "trainer" tone (e.g., *"Open the terminal and run..."* rather than *"You might want to run..."*).
- [ ] **Zero Options:** Provides exactly **one linear path** to completion. Omit branching paths, advanced alternatives, or configuration variants entirely.

##### Structural Requirements
- [ ] **Guaranteed Success:** Restricts the tutorial to a completely controlled, predictable environment so that any reader can reach the end without encountering errors.
- [ ] **Immediate Time-to-Value:** Starts the very first step immediately without long structural, philosophical, or architectural preambles.
- [ ] **No Deep Concepts:** Cuts conceptual explanations down to the absolute bare minimum required to complete the immediate step. 
- [ ] **Concrete Outcomes:** Ensures the reader builds or executes a real, tangible, and visible artifact (e.g., a "Hello World" app or a basic API response).

##### 🚫 Red Flags (What to Remove)
* *“Alternatively, you could also configure this by…”* (Move alternative paths to a **How-To Guide**).
* *“To understand why this protocol uses a distributed consensus model…”* (Move architectural context to an **Explanation**).

---

#### 🛠️ 2. How-To Guides (Goal-Oriented)
*Use this checklist for practical recipes designed to help an intermediate or advanced user solve a specific, real-world task.*

##### Core Intent & Tone
- [ ] **Goal-oriented:** Answers a specific question or solves a real-world problem (e.g., *"How to secure a webhook endpoint"*).
- [ ] **Practical & Action-Focused:** Maintains a direct, functional tone that assumes the reader is already working on a live project and just needs the steps.
- [ ] **Adaptable & Versatile:** Accounts for real-world variables, offering specific configuration choices or edge-case handling relevant to the task.

##### Structural Requirements
- [ ] **Clear Prerequisites:** States the required starting state clearly, assuming the user already has basic proficiency and a running environment.
- [ ] **Actionable Titles:** Begins the title with an action verb, a gerund, or a functional phrase (e.g., *"Integrating X with Y"* or *"How to export data"*).
- [ ] **Result Verification:** Includes clear checkpoints showing the reader how to verify that each major step worked correctly before moving on.
- [ ] **Stripped of Theory:** Strips out conceptual sidebars and structural definitions entirely, leaving only the specific steps required for execution.

##### 🚫 Red Flags (What to Remove)
* *“Before we begin, let’s define what a webhook architecture is…”* (Move definitions to an **Explanation**).
* *“Now that you’ve done this, let's look at the full API schema parameters…”* (Move schema dictionaries to a **Reference** guide).

---

#### 📊 3. Reference Guides (Information-Oriented)
*Use this checklist for austere, highly organized data sheets that users consult briefly while actively coding or configuring.*

##### Core Intent & Tone
- [ ] **Information-oriented:** Serves strictly to describe the mechanics, limits, inputs, and outputs of a system component.
- [ ] **Austere & Neutral:** Maintains a completely objective, dry, and professional tone that omits narrative prose, storytelling, or introductory fluff.
- [ ] **Highly Structural:** Organizes the layout with predictable, consistent visual formatting (tables, lists, dictionaries) so it can be scanned in seconds.

##### Structural Requirements
- [ ] **Strict Data Consistency:** Forces every reference page of a specific type (e.g., API endpoints, CLI commands, configuration parameters) to follow the exact same structure and headings.
- [ ] **Exhaustive Scope:** Covers **100%** of the parameters, error codes, data types, and default values for that component.
- [ ] **Code/Data Layouts:** Isolates key information in tables or blocks, separating properties, types, requirements, and short descriptions cleanly.
- [ ] **Zero Instructional Steps:** Describes *what something is*, never *how to use it* in a multi-step workflow.

##### 🚫 Red Flags (What to Remove)
* *“To use this command to deploy an application, first create a directory and then…”* (Move deployment steps to a **How-To Guide**).
* *“We chose to format our responses in JSON because of legacy system requirements…”* (Move historical context to an **Explanation**).

---

#### 🧠 4. Explanation (Understanding-Oriented)
*Use this checklist for conceptual, discursive pieces that build the user’s broader mental model and answer the question "Why?".*

##### Core Intent & Tone
- [ ] **Understanding-oriented:** Aims to illuminate concepts, explain design philosophy, or clarify architectural relationships.
- [ ] **Discursive & Explanatory:** Employs analogy, historical context, comparison, and structured arguments to help a user comprehend a complex topic.
- [ ] **Multi-Perspective:** Explores multiple angles, weighing pros and cons of different structural choices or operational models.

##### Structural Requirements
- [ ] **High-Level Visuals:** Leverages architectural diagrams, flowcharts, or conceptual models to illustrate relationships between systems.
- [ ] **Context-Driven:** Explains historical motivations, system constraints, security implications, or underlying technology choices clearly.
- [ ] **Deep Definitions:** Defines core terminologies and semantic schemas that govern the entire product ecosystem.
- [ ] **Zero Code Execution Blocks:** Omits multi-step command sequences or copy-paste installation instructions entirely.

##### 🚫 Red Flags (What to Remove)
* *“Let’s set up an environment to see this architecture in action. Step 1: Run...”* (Move active experimentation to a **Tutorial** or **How-To Guide**).
* *“The valid string types for this configuration property are…”* (Move field-level definitions to a **Reference** guide).

---

#### 🗺️ Peer-Review Quick Matrix

When performing a doc audit or peer review, use this rapid-fire test to check if content has drifted across its boundaries:

| If the text contains... | ...and the page is a **Tutorial** | ...and the page is a **How-To** | ...and the page is a **Reference** | ...and the page is an **Explanation** |
| :--- | :--- | :--- | :--- | :--- |
| **"Alternatively, you could..."** | ❌ Remove it. |  Keep it (if task-relevant). | ❌ Remove it. |  Keep it (for comparison). |
| **Step-by-step commands** |  Keep it (one path). |  Keep it (task-focused). | ❌ Remove it. | ❌ Remove it. |
| **API Parameter tables** | ❌ Remove it. | ❌ Remove it. |  Keep it. | ❌ Remove it. |
| **Historical/Design choices** | ❌ Remove it. | ❌ Remove it. | ❌ Remove it. |  Keep it. |
