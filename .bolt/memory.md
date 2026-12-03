# Project memory

## Product intent & audience

- Vite + React project in early stages; no product-specific features inferred yet.
- User's immediate goal was repository hosting/publishing workflow (GitHub integration), suggesting interest in sharing or deploying the project.

## Brand personality & voice

- No project-specific brand context inferred yet; see `.bolt/prompt` for standing design/global instructions.

## Visual design & UX direction

- Tech stack context (not restating `.bolt/prompt` rules): Tailwind CSS utility classes, React hooks, lucide-react icons are the established component/icon patterns for this codebase; avoid introducing additional UI/icon/theme dependencies.

## Decisions, constraints & rationale

- GitHub connection and repo visibility changes require the user's own GitHub authorization; assistant cannot perform account-level actions — workflow guidance was provided instead (Bolt GitHub icon → authorize → create repo; visibility changed via GitHub Settings → Danger Zone).
- New Bolt-created repos default to private; user must manually switch to public.
- Distinguished GitHub repo link (`https://github.com/<user>/<repo>`) from Bolt's Publish feature for publicly viewable websites — user may conflate the two.
- Referenced Bolt support docs: https://support.bolt.new/integrations/git#create-a-new-repository-from-a-bolt-project

## Open questions & assumptions

- Assumed the user wanted code hosting (GitHub), not public website deployment; unresolved which they actually need.
- No repository name, GitHub username, or project purpose known yet.
- Whether the project will eventually be deployed (and to what platform) is unknown.