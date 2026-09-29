brew install moderneinc/moderne/mod

https://docs.openrewrite.org/recipes

 mvn rewrite:run   -Drewrite.activeRecipes=org.openrewrite.maven.UpgradeDependencyVersion   -Drewrite.options="groupId=com.google.guava,artifactId=*,newVersion=33.5.0-jre"

----
https://github.com/jorshali/developers-guide-to-ai/tree/main/part4

D:\xxx\dev\ai\developers-guide-to-ai\part4>python -m venv .venv

D:\xxx\dev\ai\developers-guide-to-ai\part4>.venv\Scripts\activate.bat

D:\xxx\dev\ai\developers-guide-to-ai\part4>pip install -r requirements.txt

D:\xxx\dev\ai\developers-guide-to-ai\part4>pip install jupyter

D:\xxx\dev\ai\developers-guide-to-ai\part4>jupyter notebook .

----
Claude code: ask your input tool

https://www.demoproapp.com/

https://github.com/nextlevelbuilder/ui-ux-pro-max-skill

❯ @"claude-code-guide (agent)"  how to create skills

The better the input the better the output

---- 

Resilience design
* https://www.geeksforgeeks.org/system-design/microservices-resilience-patterns/

* https://aws.amazon.com/blogs/database/building-resilient-applications-design-patterns-for-handling-database-outages/

* https://www.codecentric.de/en/knowledge-hub/blog/resilience-design-patterns-retry-fallback-timeout-circuit-breaker

* https://codefarm0.medium.com/resilience-patterns-in-distributed-systems-bc847ee2533c

* 

----
Swagger ui with CSRF protection
* https://www.javathinking.com/blog/spring-boot-3-configure-spring-security-to-allow-swagger-ui/
```
Method 2: Spring Boot & Springdoc OpenAPI
If your API documentation is auto-generated in a Java ecosystem using springdoc-openapi, you don't need to write custom JavaScript. You can toggle this behavior directly from your configuration file.
Add the following property to your application.properties or application.yml:
properties
# Automatically extracts XSRF-TOKEN from cookies and sends it in the X-XSRF-TOKEN header
springdoc.swagger-ui.csrf.enabled=true
Use code with caution.
Note: Ensure your Spring Security setup is also configured to accept X-XSRF-TOKEN as a valid header name (which is the default configuration for CookieCsrfTokenRepository.withHttpOnlyFalse()).
```

------------
AGENTS.md vs copilot instructins vs CLAUDE.md
* https://writoria.net/agents-md-vs-copilot-instructions-vs-claude-md/

[AGENTS.md](https://agents.md/) is a simple, open format for guiding coding agents.

Think of AGENTS.md as a README for agents: a dedicated, predictable place to provide context and instructions to help AI coding agents work on your project.

* https://agents.md/
* https://github.com/agentsmd/agents.md
* https://agents.md/#examples
* https://code.visualstudio.com/docs/agent-customization/custom-instructions#_use-an-agentsmd-file
* https://github.blog/changelog/2025-08-28-copilot-coding-agent-now-supports-agents-md-custom-instructions/
* https://dev.to/valyuai/claude-code-now-supports-agentsmd-natively-heres-how-it-actually-works-5nl
* https://josealopez.dev/en/blog/agents-md-java-spring-boot


```
# AGENTS.md vs CLAUDE.md (the fallback rule)

<v-clicks>

- **`AGENTS.md`** is the cross-tool convention (Codex, etc.)
- **Since 2.1.277, Claude Code reads `AGENTS.md` — but only when the project has no `CLAUDE.md`** (toggle: `/config` → **Project instructions**; not yet on Bedrock / Vertex / Foundry)
- **The trap that remains**: with *both* files present, `CLAUDE.md` wins and `AGENTS.md` is silently ignored
- **Bridge pattern** — reference `AGENTS.md` from `CLAUDE.md` so Claude Code picks up both:

```markdown
# CLAUDE.md
…project-specific guidance for Claude Code…

## Cross-tool conventions
See @AGENTS.md for conventions shared with Codex and other agentic tools.


- The `@` import keeps a single source of truth without duplicating content

</v-clicks>
```