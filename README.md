# Orbit CLI & SDK (`dfg-orbit-python`)

> **Status:** Private Alpha — Core SDK<!--, CLI implementation,--> and Framework Plugin are currently under active development in private repositories. This public repository serves as the official home for architectural documentation, declarative configuration schemas, CLI implementation and examples. <!--, and upcoming community plugin specifications.-->

**Orbit** is an open-core SDK, CLI tool, and framework designed to simplify Docker image builds and Kubernetes microservice deployments. Built around sensible defaults and declarative configuration files, Orbit removes Kubernetes boilerplate unless custom overrides are explicitly needed—supporting both monorepo and multi-repo architectures.



---

## Architecture & Repository Structure

Orbit follows a modular **open-core** design that separates domain models and core business logic into an internal **SDK**, keeps the **CLI** as a thin access point, and supports an extensible plugin ecosystem for <!--both--> private enterprise automation:<!-- and future community integrations:-->

<!--CommPlugins["Community Plugins Interface\n(Planned)"]--> <!-- this goes in the empty space below-->
```mermaid
graph TD
    subgraph Public ["Public Repository (dfg-orbit-python — Docs & Specs)"]
        Docs["Architecture Docs & Roadmap"]
        Configs["CLI, Configuration Schemas & Examples\n(.orbit.workspace, .orbit.project & .orbit)"]

    end

    subgraph Private ["Private Repositories (Active Development)"]
        SDK["Orbit Core SDK\n(Models, Repo Orchestration & Business Logic)"]
        Framework["Orbit Framework Plugin\n(Auto-scaffolding & Project Sync)"]
    end

    subgraph Infra ["Managed / Target Tooling"]
        Docker["Docker Engine"]
        Helm["Helm / Kubernetes"]
    end

    Framework -. "Consumes SDK Programmatically" .-> SDK
    Framework -. "Generates & Syncs (Optional)" .-> Configs
    
    Configs --> SDK
    SDK --> Docker
    SDK --> Helm
``` 
<!--CommPlugins -. "Extends (Planned)" .-> CLI--> <!--this goes in the empty space above-->

#### Multi-Repository Project Structure

* **[my-workspace/](./examples/workspace/)** — Workspace folder (workspace name)
  * **[my-proyect-1/](./examples/workspace/my-project-1/)** — Project under my-workspace
    * [.orbit](./examples/workspace/my-project-1/.orbit) — Build and Release configuration file.
    * [.orbit.project](./examples/workspace/my-project-1/.orbit.project) — Project configuration file, links the project to the workspace.
    * [AGENTS.md](./examples/workspace/my-project-1/AGENTS.md) — AI Agent Context File
    * [CLAUDE.md](./examples/workspace/my-project-1/CLAUDE.md) — AI Agent Context File
    * [GEMINI.md](./examples/workspace/my-project-1/GEMINI.md) — AI Agent Context File
  * **[my-project-2/](./examples/workspace/my-project-2/)** — Project under my-workspace
    * **[.orbit.envs](./examples/workspace/my-project-2/.orbit.envs/)** — Release configuration files per environment (optional)
        * .orbit.dev
        * .orbit.qa
        * .orbit.prod
    * [.orbit](./examples/workspace/my-project-2/.orbit) — Build and Release configuration file.
    * [.orbit.project](./examples/workspace/my-project-2/.orbit.project) — Project configuration file, links the project to the workspace.
    * [AGENTS.md](./examples/workspace/my-project-2/AGENTS.md) — AI Agent Context File
    * [CLAUDE.md](./examples/workspace/my-project-2/CLAUDE.md) — AI Agent Context File
    * [GEMINI.md](./examples/workspace/my-project-2/GEMINI.md) — AI Agent Context File
  * [.env](./examples/workspace/.env) — Env file to inject KEY-VALUES to the different configuration files on runtime (.gitignore)
  * [.orbit.workspace](./examples/workspace/.orbit.workspace) — Workspace configuration file (integrations, registries, repositories, etc.)


#### Mono Repository Project Structure

* **[my-project/](./examples/my-project/)** — Project folder (mono repository "workspace" name)
  * [.env](./examples/my-project/.env) — Env file to inject KEY-VALUES to the different configuration files on runtime (.gitignore)
  * [.orbit](./examples/my-project/.orbit) — Build and Release configuration file
  * [.orbit.project](./examples/my-project/.orbit.project) — Project configuration file (integrations, registries, repositories, etc.)
  * [AGENTS.md](./examples/my-project/AGENTS.md) — AI Agent Context File
  * [CLAUDE.md](./examples/my-project/CLAUDE.md) — AI Agent Context File
  * [GEMINI.md](./examples/my-project/GEMINI.md) — AI Agent Context File


*[.orbit.project](./examples/my-project/.orbit.project) behaves exactily the same as the [.orbit.workspace](./examples/workspace/.orbit.workspace) in mono-repository configurations.*

---

### Component Breakdown

| Component | Current Visibility | Description |
| :--- | :--- | :--- |
| **Docs, Schemas & Orbit CLI (`dfg-orbit-python`)** | Public (Apache-2.0) | Official architectural documentation, configuration schemas (`.orbit.workspace`, `.orbit.project` & `.orbit`), [examples](./examples/), AI agent context specifications (`AGENTS.md`) and command-line entrypoint that parses user flags and delegates execution directly to the Core SDK. |
| **Orbit Core SDK** | Private *(Public release planned post-refinement)* | Defines domain models, repository manipulation, and business logic. Exposes a programmatic API so the CLI and extensions share a single source of truth. |
| **`orbit-framework` (Plugin)** | Private | Proprietary extension layer built on top of the Core SDK that automates configuration scaffolding and keeps multi-repo / monorepo projects in sync. |

---

## Configuration Hierarchy

Orbit organizes repositories into two clear levels so teams can manage single services or complex multi-repo ecosystems without duplicating boilerplate:

1. **Workspace Level (`.orbit.workspace`):** Defines global settings, shared registries, target Kubernetes clusters, and repository mappings (monorepo paths or external Git repositories).
2. **Project / Service Level (`.orbit.project` and `.orbit`):** Defines individual microservice build contexts, sensible deployment defaults, and optional overrides for Docker or Helm values.

*(See the [/examples](./examples/) directory for manual configuration templates while the CLI MVP and plugin integration are finalized).*

---

## Roadmap

- [x] Framework plugin architecture for auto-scaffolding & project sync *(Private Repo)*
- [x] Declarative configuration schema design (`.orbit.workspace`, `.orbit.project` & `.orbit`)
- [x] Separate Core SDK into a standalone, independently versioned repository
- [ ] Protobuf contract definitions & code generation for core domain models *(In Progress)*
- [ ] Core SDK MVP (Repo orchestration & programmatic API) *(Private Alpha)*
- [ ] Thin Python CLI entrypoint wired to the Core SDK *(Private Alpha)*
- [ ] Bundle/manage internal tool binaries (Docker, Helm) to guarantee zero-dependency execution <!--- [ ] Public release of CLI & Community Plugin SDK with contributor onboarding guidelines-->
- [ ] Multi-language codegen from shared Protobuf contracts for standalone CI/CD CLI binary

---

## License

This public CLI repository is licensed under the **Apache-2.0 License**.
