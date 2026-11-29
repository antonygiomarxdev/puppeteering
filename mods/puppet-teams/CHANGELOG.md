# puppet-teams

## 0.5.0

### Minor Changes

- 077d1e5: The learning loop: a rule change is probed blind (tools/probe-blind.mjs, the judge agent, the probe skill) before it is adopted, and every pile ends with a reflector that writes at most one observed lesson (REQ-17). Merging is the owner's choice per project: `.puppeteering/config.json` with `"merge": "owner"` (the default) or `"auto"`, enforced by a PreToolUse hook; the reviewer ends with a merge recommendation (REQ-18).
- 3796217: The merge gate is a coarse word rule instead of a shell parser: under owner it denies a command that holds push with main or master, or merge with gh or pulls, in any form, and asks for a command that only mentions them to be rewritten. The README says what it cannot see and how to turn on GitHub branch protection, the real gate.

### Patch Changes

- b39a0fd: The README names the classic protection button and the status-check option as GitHub shows them, and says private repositories need a paid plan for branch protection.
- 56c6e3d: The README's branch-protection steps are accurate for GitHub: the agents need their own account or app, rulesets keep the bypass list empty, classic rules turn on "Do not allow bypassing", and auto uses required status checks.
- 2564ba1: The merge gate also catches a push to main or master wrapped in bash -c, a subshell, backticks or a redirection, and no longer denies a push whose later line or comment names main.
- fd446c0: The merge gate reads command substitution inside double quotes and process substitution, scans in linear time, and denies a command too long or nested too deep to read instead of letting it through.
- 64d8867: The merge gate splits shell text the way the shell does: a quoted # or a quoted option value no longer hides a push to main, and only text a shell runs (bash -c, eval) is read again as commands.

## 0.4.0

### Minor Changes

- edbc1b3: Add tester and reviewer agents
