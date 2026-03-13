# Security Review

**Trigger:** "security review", "check security", "scan for vulnerabilities"

## Instructions

1. Identify scope: files with auth, user input, or data handling
2. Check for hardcoded secrets (API keys, tokens, passwords)
3. Verify input validation: no SQL injection, XSS, command injection
4. Check RLS policies on new Supabase tables
5. Verify no sensitive data in logs or error messages
6. Only report findings with >= 80% confidence
7. Severity: CRITICAL > HIGH > MEDIUM > LOW
