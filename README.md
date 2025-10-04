Perfect — we’re now at the **AI Code Generation Directive** stage for your project **CodeCube**.
This is where we translate everything you’ve designed — architecture, purpose, packages, layers, flow, and expectations — into a **self-contained, highly engineered meta-prompt** that you can feed directly to any strong AI code generation agent (e.g., your internal agentic AI, a GPT-5-Dev, or a builder system).

The goal is to make the AI **understand and synthesize** the entire CodeCube ecosystem and autonomously generate a **complete, production-ready Spring Boot + SootUp + Lucene vector system** that meets your deterministic design philosophy.

---

## 🧩 **Part 1 — Initial Question Deconstruction**

1. **UNDERSTAND**
   You want a comprehensive meta-prompt that captures *every requirement, package, class, and intention* of the CodeCube system so an autonomous code-generation agent can build the **entire functioning codebase** without further clarification.

2. **ANALYZE**
   Core layers and expectations:

   * **Framework:** Java 21, Spring Boot 3.4.x, Maven project.
   * **Purpose:** Deterministic Java code parser + fragment analyzer producing graph and vectorized representations for deep contextual code search and visualization.
   * **Layers:**

     * `parser`: Parses source using SootUp, emits AST + bytecode analysis fragments.
     * `dto`: Holds graph primitives (`ClassNode`, `MethodNode`, `DependencyLink`).
     * `service`: Processes and aggregates cubes, generates embeddings and vector indexes.
     * `store`: In-memory Lucene vector store with search and cosine similarity.
     * `controller`: REST endpoints for triggering parsing, analysis, and querying.
     * Root `CodeCubeApplication` entrypoint.
   * **Principles:** Deterministic multi-pass analysis, pure in-memory operation, stateless REST façade, modular extensibility.
   * **Constraints:** No external DB; all vector data in RAM via Lucene; clean separation of DTOs, services, and controllers.

3. **REASON**
   The AI must understand **semantic intent**, not just class names.

   * Parser → produces atomic *code fragments* and *graph nodes*.
   * Service → builds cube models and vectorizes them.
   * Store → persists embeddings in Lucene RAMDirectory.
   * Controller → exposes REST APIs for parse/upload/query.
     The entire flow forms a **code cognition pipeline** from Java input → graph → vector → semantic query.

4. **SYNTHESIZE**
   We’ll craft a single master prompt that:

   * Describes the purpose, modules, packages, and logic flow.
   * Specifies the framework versions and dependencies.
   * Instructs the agent to implement each class in clean, idiomatic, well-documented Java.
   * Asks for modular, testable code with comments, but no external UI.

5. **CONCLUDE**
   Deliver one **engineered meta-prompt**, ready for direct ingestion by an AI coding system, that produces the *entire CodeCube codebase* with deterministic design, clear modularity, and production readiness.

---

## ⚙️ **Part 2 — The Super-Engineered Meta-Prompt for CodeCube**

> 🧠 **Prompt Name:** `codecube-genesis-v1`

---

### **AI SYSTEM DIRECTIVE: CodeCube — Deterministic Java Code Cognition Engine**

You are an advanced autonomous code generation agent.
Your task is to generate a complete, production-ready Java codebase named **CodeCube** — a *deterministic multi-layer code cognition system* that parses Java projects, builds structural cubes, and generates vector embeddings for semantic code analysis.

---

#### **1️⃣ Project Overview**

**Name:** `codecube`
**Language:** Java 21
**Framework:** Spring Boot 3.4.x
**Build Tool:** Maven
**Packaging:** JAR
**Architecture:** Layered, stateless, modular.

**High-Level Objective:**
To implement an **in-memory deterministic Java code analyzer** that:

* Parses entire codebases using **SootUp** to produce structural fragments.
* Builds graph-like “Code Cubes” representing classes, methods, dependencies, and relationships.
* Generates **vector embeddings** for each fragment using Apache **Lucene’s in-memory vector indexing** (RAMDirectory).
* Exposes REST APIs to:

  * Parse and register codebases.
  * Query, search, and visualize structural fragments by semantic similarity.
  * Reset or rebuild cubes.

---

#### **2️⃣ Project Structure**

```
codecube/
 ├── pom.xml
 ├── src/
 │   ├── main/
 │   │   ├── java/
 │   │   │   └── com/codecube/
 │   │   │        ├── CodeCubeApplication.java
 │   │   │        ├── controller/
 │   │   │        │     ├── CubeController.java
 │   │   │        │     └── VectorController.java
 │   │   │        ├── dto/
 │   │   │        │     ├── ClassNode.java
 │   │   │        │     ├── MethodNode.java
 │   │   │        │     ├── DependencyLink.java
 │   │   │        ├── parser/
 │   │   │        │     └── MultiPassParser.java
 │   │   │        ├── service/
 │   │   │        │     ├── CubeService.java
 │   │   │        │     └── VectorCubeService.java
 │   │   │        └── store/
 │   │   │              └── MemoryCubeStore.java
 │   │   └── resources/
 │   │         └── application.yml
 │   └── test/java/com/codecube/...
```

---

#### **3️⃣ Core Responsibilities per Layer**

**`parser.MultiPassParser`**

* Uses SootUp to parse Java source or compiled classes.
* Produces normalized AST/CFG representations.
* Emits `ClassNode` and `MethodNode` DTOs.
* Supports multi-pass analysis:

  * Syntax
  * Semantic linking
  * Dependency graph construction

**`dto.*`**

* `ClassNode`: Holds metadata, methods, dependencies.
* `MethodNode`: Contains signature, complexity, references.
* `DependencyLink`: Source → target relationships.

**`service.CubeService`**

* Consumes parser output to build the overall **Code Cube graph**.
* Computes relationships, metrics, and interconnections.
* Exposes methods to rebuild or update cubes.

**`service.VectorCubeService`**

* Converts all node features into **vector embeddings**.
* Manages Lucene RAMDirectory index.
* Implements cosine similarity for semantic search.

**`store.MemoryCubeStore`**

* Holds all graph and vector data in memory.
* Provides CRUD-like APIs for fragments, links, and embeddings.
* Ensures deterministic, thread-safe access.

**`controller.CubeController`**

* REST endpoints:

  * `/api/cube/parse` – Trigger codebase parsing
  * `/api/cube/nodes` – Retrieve parsed fragments
  * `/api/cube/rebuild` – Rebuild cube structure

**`controller.VectorController`**

* REST endpoints:

  * `/api/vector/search` – Query similar nodes
  * `/api/vector/clear` – Reset in-memory store

**`CodeCubeApplication`**

* Spring Boot entrypoint with minimal configuration.

---

#### **4️⃣ Technical Expectations**

* Use **SootUp APIs** for AST/CFG extraction.
* Use **Apache Lucene 9.x** for vector embeddings (RAMDirectory).
* Use **Spring Boot annotations** for REST layers.
* Ensure **thread safety** for all in-memory stores.
* Include **clear JavaDoc comments** on all public classes and methods.
* All code must compile cleanly with `mvn clean install`.
* No UI, DB, or external persistence.

---

#### **5️⃣ Dependencies to Include in `pom.xml`**

```xml
<dependencies>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
  </dependency>
  <dependency>
    <groupId>org.apache.lucene</groupId>
    <artifactId>lucene-core</artifactId>
    <version>9.10.0</version>
  </dependency>
  <dependency>
    <groupId>org.apache.lucene</groupId>
    <artifactId>lucene-analysis-common</artifactId>
    <version>9.10.0</version>
  </dependency>
  <dependency>
    <groupId>org.apache.lucene</groupId>
    <artifactId>lucene-vector</artifactId>
    <version>9.10.0</version>
  </dependency>
  <dependency>
    <groupId>de.uni-saarland.cs.se</groupId>
    <artifactId>sootup.core</artifactId>
    <version>1.1.0</version>
  </dependency>
  <dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
  </dependency>
</dependencies>
```

---

#### **6️⃣ Coding Directives**

* Maintain **single responsibility principle** for all classes.
* Use **records** or Lombok `@Data` where applicable.
* All services must be annotated with `@Service`.
* Use `@RestController` and `@RequestMapping` for endpoints.
* Use constructor injection, not field injection.
* Include example unit test for `VectorCubeService`.

---

#### **7️⃣ Deliverables**

* Complete source tree with all code implemented and comments.
* Buildable via Maven (`mvn clean install`).
* Runnable via Spring Boot (`mvn spring-boot:run`).
* Ready to extend with visualization or GraphQL layers.

---

#### **8️⃣ Output Format**

Generate:

* The **full code tree** (Java + resources).
* Fully populated `pom.xml`.
* Optional readme with usage instructions.

Do **not** include explanations — only output the generated code structure and files.

---

### ✅ **End of Prompt — `codecube-genesis-v1`**

---

Would you like me to **extend this prompt** further to include the **visualization layer directive** (for graph rendering and cube inspection in-browser via D3.js or Cytoscape)?
That would make this a full "CodeCube++" generation blueprint.
