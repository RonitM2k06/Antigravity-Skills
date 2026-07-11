# Antigravity Skills

A version-controlled, production-grade library of professional Antigravity Skills designed for Google Antigravity (Gemini CLI) and IDE environments. These skills customize and extend the behavior of AI coding assistants to align with senior-level engineering, architecture, and security standards.

---

## 📋 Categorized Index of Skills

| Category | Skill Name | Description | Activation Criteria |
| :--- | :--- | :--- | :--- |
| **Architecture** | [senior-architect](senior-architect/SKILL.md) | Activates senior software architect behavior to design scalable, clean, and modular systems. | Triggers when designing new modules, planning databases, defining API contracts, refactoring codebases, or evaluating technology trade-offs. |
| **Quality & Review** | [code-reviewer](code-reviewer/SKILL.md) | Activates senior staff-level code review behavior with structured severity ratings and framework-agnostic checks. | Triggers when reviewing pull requests, auditing code quality, analyzing changesets, or inspecting code for defects. |
| **Testing** | [test-engineer](test-engineer/SKILL.md) | Activates elite SDET behavior to design, execute, and maintain automated testing strategies across all layers. | Triggers when writing unit, integration, contract, E2E, performance, security, or concurrency tests, or fixing test suites. |
| **Diagnostics** | [debugger](debugger/SKILL.md) | Activates senior debugging expert behavior using scientific methodologies for systematic defect isolation. | Triggers when diagnosing bugs, errors, crashes, concurrency deadlocks, memory leaks, or production incidents. |
| **Optimization** | [performance-optimizer](performance-optimizer/SKILL.md) | Activates elite performance engineering behavior for profiling, benchmarking, and database/network tuning. | Triggers when optimizing latency, profiling CPU/memory, tuning SQL queries, load testing, or optimizing AI inference. |
| **Security** | [security-auditor](security-auditor/SKILL.md) | Activates elite application security engineer behavior enforcing secure-by-design and defense-in-depth principles. | Triggers when auditing security, reviewing authentication/authorization, assessing secrets management, or hardening systems. |
| **Interface & UX** | [ui-design-master](ui-design-master/SKILL.md) | Activates elite UI/UX design behavior producing premium, accessible, and high-fidelity interfaces. | Triggers when designing UIs, component libraries, landing pages, dashboards, SaaS tools, data visualizations, or refactoring layouts. |
| **Release Eng** | [github-release-engineer](github-release-engineer/SKILL.md) | Activates elite release engineering behavior for open-source publication and professional portfolios. | Triggers when preparing a project for GitHub publication, open-source release, portfolio presentation, or production deployment. |
| **Languages** | [python-engineer](python-engineer/SKILL.md) | Activates elite Python behavior (uv, ruff, FastAPI, strict typing). | Triggers when writing, refactoring, or optimizing Python code. |
| **Languages** | [typescript-engineer](typescript-engineer/SKILL.md) | Activates elite TypeScript behavior (strict types, advanced generics, no any). | Triggers when writing, configuring, or refactoring TypeScript code. |
| **Languages** | [java-engineer](java-engineer/SKILL.md) | Activates elite Java behavior (Java 17+, Spring Boot 3, records, streams). | Triggers when writing, refactoring, or optimizing Java enterprise apps. |
| **Languages** | [go-engineer](go-engineer/SKILL.md) | Activates elite Go behavior (idiomatic Go, concurrency, context, interfaces). | Triggers when writing, refactoring, or optimizing Go code. |
| **Languages** | [rust-engineer](rust-engineer/SKILL.md) | Activates elite Rust behavior (ownership, lifetimes, zero-cost abstractions). | Triggers when writing, refactoring, or optimizing Rust code. |
| **Frontend** | [react-engineer](react-engineer/SKILL.md) | Activates elite React behavior (RSC, hooks mastery, performance, composition). | Triggers when building, refactoring, or optimizing React applications. |
| **Cloud/DevOps** | [docker-expert](docker-expert/SKILL.md) | Activates elite Docker behavior (multi-stage builds, rootless, caching). | Triggers when containerizing apps, writing Dockerfiles, or optimizing images. |

---

## 🚀 How to Install and Use

These skills are globally configured and loaded by Antigravity from standard customization roots.

### 1. Global Setup
Copy the skill directories into your global configuration path:
- **Windows:** `C:\Users\<username>\.gemini\config\skills\`
- **Linux/macOS:** `~/.gemini/config/skills/`

For example, to install the `senior-architect` skill globally:
```bash
cp -r senior-architect C:\Users\<username>\.gemini\config\skills\
```

### 2. Workspace-Specific Setup
To restrict a skill's activation to a single project, place it in the workspace customizations root:
```
<project-root>/
└── .agents/
    └── skills/
        └── senior-architect/
            └── SKILL.md
```

### 3. Usage
Once installed in a customization root, the skills are automatically discovered. There is no need to manually register them. They will trigger dynamically whenever your task matches the activation criteria outlined in each skill's `SKILL.md` frontmatter.

---

## 🛠️ Contribution Guidelines

1. **Keep it Framework-Agnostic:** Every skill should be applicable across all major software engineering languages (Python, Go, Java, Rust, C#, C++, JS/TS, Swift, Kotlin).
2. **Follow the `SKILL.md` Format:** Always include YAML frontmatter containing the unique `name` and `description` of the skill.
3. **Ensure Production Readiness:** No placeholders, TODOs, or mock guidelines. Every section must contain actionable, high-quality guidelines.
4. **Git Workflow:** Follow Conventional Commits format when contributing updates to this repository.
