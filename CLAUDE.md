# 1p-local-auth

Claude Code plugin. Manages local dev OAuth credentials via 1Password using `op run`.

## Structure

```
.claude-plugin/plugin.json   # Plugin manifest (name, version, author)
skills/
  {skill-name}/
    SKILL.md                 # Skill definition (frontmatter + instructions for Claude)
    references/              # Optional: supporting reference files cited in SKILL.md
```

## Skills

| Skill | Purpose |
|-------|---------|
| `/setup-local-auth` | Full interactive setup wizard — run once per project |
| `/auth-status` | Read-only diagnostic of credential state |
| `/auth-inject` | Preflight `op run` validation without starting server |
| `/auth-rotate` | Update a single credential in the 1Password item |
| `/teardown-local-auth` | Reverse setup — removes artifacts, preserves 1Password item |

## Adding a New Skill

1. Create `skills/{skill-name}/SKILL.md` with frontmatter:
   ```yaml
   ---
   name: skill-name
   description: Trigger phrases Claude uses to auto-invoke this skill
   version: 0.1.0
   ---
   ```
2. Write instructions in the body (markdown)
3. Add reference files to `skills/{skill-name}/references/` if needed (cite as relative paths)

## Critical Gotchas

**`op run` vs `op inject` syntax — do not mix:**
- `op run --env-file=.env.local.dev.tpl`: requires **bare** references → `op://Vault/item/FIELD`
- `op inject`: requires **double-brace** references → `{{ op://Vault/item/FIELD }}`
- Using `{{ }}` with `op run` silently fails — credentials appear empty

**1Password item naming:** Use only `[a-z0-9-]` characters. The `#` character is a URL
fragment delimiter that silently breaks the `op` CLI parser.

**`.env.local` precedence:** Values in `.env.local` override `op run` injection.
`/auth-status` checks for these conflicts automatically.

## Supported Auth Frameworks

- **Better Auth** — env vars: `GOOGLE_CLIENT_ID`, `GITHUB_CLIENT_ID`, etc.
- **NextAuth / Auth.js v5** — env vars: `AUTH_GOOGLE_ID`, `AUTH_GITHUB_ID`, etc.

See `skills/setup-local-auth/references/providers.md` for full env var reference.
