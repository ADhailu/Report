AI Agent Configuration & Research Report

1. What I Did
   In this task, I developed and refined a copilot-instructions.md file to transition my AI assistant from a standard autocomplete tool into a structured "Coding Agent."
   Key changes made:
   Architectural Planning: Implemented a "Plan-First" workflow inspired by Boris Cherny (Claude Code). This forces the agent to provide a markdown plan before modifying any code.
   Naming Standards: Enforced PascalCase for classes and camelCase for variables, with a strict "Stop and Warn" protocol if I provide incorrect casing.
   Stack Enforcement: Defined the environment as Bun/TypeScript/Tailwind CSS and explicitly forbade inline styles.
   Operational Boundaries: Restricted the agent from modifying critical files like .env or package.json without explicit approval.
   Feedback Loop: Added a "Rule Evolution" section where the agent suggests its own improvements after a session.

2. What Worked
   The Planning Phase: This was the most successful configuration. By requiring "Phase 1: Plan" and "Phase 2: Confirmation," I prevented the agent from writing large blocks of code that didn't align with my architectural vision (e.g., the Login System test).
   Negative Constraints: Using "Strict Forbidden" language for inline styles successfully forced the agent to suggest Tailwind classes instead of defaulting to standard CSS.
   Contextual Awareness: Explicitly naming Bun as the runtime ensured the agent suggested bun run commands instead of npm or yarn.

3. What Didn't Work & Troubleshooting
   Vague Instructions: Initially, I used a general rule: "Be concise." The agent ignored this and provided long explanations.
   Troubleshoot: I updated the rule to "No Yapping" and added specific instructions to "Focus on code and logic." This significantly shortened the responses.
   Premature Execution: Even with a plan rule, the agent initially tried to write code alongside the plan.
   Troubleshoot: I added a "MUST NOT" clause in the ## 🛑 Strict Workflow section. Adding capitalization and clear "Phase" labels helped the LLM recognize this as a hard boundary.
   Rule Conflict: At one point, the agent was confused between "Auto-fixing" lint errors and "Stopping to ask."
   Troubleshoot: I clarified the priority in the ## 📏 Coding Standards section, giving the agent permission to auto-fix only if the user gives the "Go ahead."

4. Insights Gained
   From Chatbot to Agent: Rules transform the AI from a reactive responder to a proactive collaborator. Without rules, the AI defaults to the "path of least resistance." With rules, it follows a "path of highest quality."
   Alignment with Intent: By forcing a "Plan First" approach, the agent’s "thought pattern" now mirrors a senior developer's workflow (Design -> Review -> Implementation).
   The Power of Constraints: I learned that AI agents actually perform better when they have more constraints rather than fewer. Constraints reduce the "hallucination space" and keep the output relevant to the specific project stack.
