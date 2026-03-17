# Workshop Objectives
* Build applications using GitHub Copilot Agent Mode.
* Add custom instruction to GitHub Copilot so that you have more control over GitHub Copilot.
* Add various MCP servers to GitHub Copilot so that you build the applications more precisely.

# Planning
* Problem - what the problem are we solving
* Users - who is this for
* Features - what does MVP need
* Data - What are we consuming and storing
* Tech - What stack are we using
* UI/UX - How should this look and feel
* Document - docs and context

# Topics Covered
* Foundation: Installation, CLI basics, code exploration
* Core Skills: Testing, documentation, git operations
* Customization: CLAUDE.md, custom commands, hooks, output styles
* Extensibility: Skills, Plugins, MCP integration
* Advanced: Plan Mode, Subagents, Extended Thinking, SDK

# Creating Projects from Scratch
* Start from nothing: Empty directory + idea = working application
* Iterative development: Concept → foundation → enhancements
* Full-stack creation: UI, logic, styling, tests in one session
* Real example: Our lyrics-trainer exercise started exactly this way

# Code Exploration
* Find files, functions, patterns
* Understand system architecture
* Trace dependencies
* Identify frameworks
* Reference specific files with @path/to/file.java
* Understand unfamiliar codebases
* Trace dependencies and data flow
* Find patterns and conventions
* Generate architecture documentation

# Test Generation
* Unit test creation
* Edge case identification
* Integration tests
* Mock object setup

# Refactoring Capabilities
* Multi-file operations
* Smart refactoring
* Pattern replacement
* Modern syntax adoption

# Refactoring & Modernization
* Upgrade legacy code patterns
* Apply modern language features
* Improve code organization
* Fix anti-patterns

# Git Integration
* Commit message generation
* Branch management
* Merge conflict resolution
* Pull request creation
* Generate commit messages
* Create pull request descriptions
* Analyze diffs and changes
* Resolve merge conflicts

# Documentation Generation
* Inline comments
* README.md files
* API documentation
* Architecture docs
* CLAUDE.md project configuration (covered later)
* Architecture diagrams (Mermaid)
* Code comments and docstrings

# Debugging Workflows
* Error message analysis
* Stack trace navigation
* Configuration debugging
* Integration debugging
* Analyze error messages and stack traces
* Identify root causes
* Suggest fixes with context
* Test and verify solutions

# Working with Images
* Drag and drop images into Claude Code window
* Copy/paste with Ctrl+V (not Cmd+V even on a Mac!)
* Provide file path: "Analyze this image:/path/to/screenshot.png "
* Analyze UI designs, error screenshots, diagrams
* Generate code from visual mockups
* Debug visual issues and layouts

# Shell Integration with ?
# Slash command

# Skills

# Plugins

# MCP

# Effective Prompting & Best Practices
* Effective Prompting
* Be specific about what you want to achieve
* Provide context about your goals and constraints
* Use iterative refinement for complex tasks
* Include examples when possible to show desired
patterns
* Use file references to ground the conversation

# Best Practices
* Create a git branch first for any significant
changes
* Commit checkpoints regularly during
development
* Review all AI-generated code before accepting
* Test generated code thoroughly


# Development Process
* Start with clean git state
* Generate tests if none exist
* Commit checkpoints regularly
* Use Claude for git workflows (commits, issues, merges)
* Use git worktrees for parallel sessions on different branches
* Review changes before accepting
* Test generated code thoroughly

# Team Collaboration
* Share CLAUDE.md configurations
* Document successful patterns
* Review AI-generated code together
* Establish team conventions

# Development Workflow
1. **Document** — Write the feature spec in `context/current-feature.md`
2. **Branch** — Create a new branch (`feature/[name]` or `fix/[name]`)
3. **Implement** — Build the feature with AI assistance
4. **Create Tests** - Create unit tests for server actions
5. **Run Tests** — Verify in the browser, run `npm run build` and `npm run test`
6. **Iterate** — Adjust as needed
7. **Review** — Review AI-generated code
8. **Commit** — Only after the build passes

# AI workflow
* Diagram

# Your role
* Architect
* Collaborate with AI
* Review and guide

# Reference
* https://github.com/microsoft/github-copilot-vibe-coding-workshop
* https://github.com/github/awesome-copilot
* https://github.com/microsoft/github-copilot-workshops-full?tab=readme-ov-file
* https://github.com/microsoft/github-copilot-workshops-labs/tree/main
* https://github.com/microsoft/workshop-template/tree/main
* https://github.com/microsoft/github-copilot-modernization/tree/main
* https://learn.microsoft.com/en-us/azure/developer/java/migration/migrate-github-copilot-app-modernization-for-java-quickstart-assess-migrate

# Notes
```
you'll be the architect. The AI agent will be the builder. We'll establish a strict, repeatable workflow built around context management, custom commands, and subagents. You'll learn how to run tests, review AI output critically, and catch mistakes before they become problems.

The focus isn't on syntax — it's on workflow: how to communicate with these tools, how to iterate on their output, and how to build complete projects faster than you ever could before.

the technology stack is not the point. Everything you learn here — the planning process, prompting strategies, context management, documentation practices — applies to any stack, any project type. If you walk away understanding the workflow, you can apply it anywhere.

start by creating a project spec file with all the main features that I want

Bootstrap Your Projects

project context - instructions file

Coding Standards & Interaction Rules
```

# Key Principles for Good Prompts

**1. Be Specific About Features**
Don't say "user authentication" - say "email/password login with JWT tokens, password reset flow, and protected routes"

**2. Define Your Tech Stack**
Don't let AI guess. Specify: React or Vue? Tailwind or styled-components? REST or GraphQL?

**3. Set Quality Expectations**

- Mention error handling
- Request loading states
- Ask for responsive design
- Specify accessibility needs

**4. Provide Context**
If this component fits into existing code, explain that. "This will integrate with my existing Express API that returns user data in this format: {...}"

**5. Break Down Complex Tasks**
Instead of "build a complete dashboard," start with "create the layout structure with sidebar and main content area, then we'll add components one by one"

**6. Give Visual References**
"Make it look like Stripe's dashboard" or "use a card-based layout like Trello" gives AI clear direction

**7. Ask for Explanation When Learning**
Add: "Explain your approach and any important implementation details" when you want to understand, not just copy-paste

## Example Template

In large projects, I generally create my context documents before I do any prompts. This has a ton of information about what I want how I want it built. Then I'll tell the AI to read those documents, but if you're prompting directly with no context files, this is a good template to use:

```
I want to build [SPECIFIC FEATURE/COMPONENT]

FEATURES:
- [Feature 1]
- [Feature 2]
- [Feature 3]

TECHNICAL REQUIREMENTS:
- [Framework/Library versions]
- [Styling approach]
- [State management if relevant]

CONSTRAINTS:
- [Any limitations or requirements]
- [Performance considerations]
- [Browser support needs]

CONTEXT:
[Any relevant existing code or architecture]

[OPTIONAL: Start with X, then we'll add Y]
```