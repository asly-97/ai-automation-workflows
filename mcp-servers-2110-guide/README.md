# MCP Servers 2.11.0: The Filesystem Server Goes Strict, Plus Two Security Fixes

The MCP reference servers reached version 2.11.0 on GitHub on January 1, 2027 (release published 21:21 UTC). The filesystem server jumped to 3.0.0 with breaking changes, and the git and fetch servers both moved to 2027.1.1 with security fixes. The release notes contain no benchmark scores.

Episode: [Agentic Pod EP143 on YouTube](https://youtu.be/AtloZFky8wQ)

## What is new

- Filesystem server 3.0.0 refuses any argument a tool does not declare. Before, an extra argument was ignored, so edit_file with `dry_run: true` in place of `dryRun: true` really edited the file.
- The filesystem server refuses to start with an unknown option. A mistyped `--readonly` used to be skipped with a warning and the server started writable. A directory whose name starts with a dash goes after `--` or as a path such as `./--name`.
- Filesystem small wins: edit_file computes one line diff per call, read_media_file and file resources are bounded, an excludePatterns name with no `*` matches literally, a search_files pattern starting with `#` or `!` matches as a name, and minimatch 11.0.25 or later is required.
- Git server 2027.1.1 security fix: error messages no longer return a credential in a remote-helper address that Git put together itself. A failed fetch in a partial clone could quote a token when an `insteadOf` rule built the remote address, or when the remote was defined in a `.git/remotes` or `.git/branches` file. The server now looks up every address a remote can resolve to and withholds each one that could hold a credential (GHSA-767g-jfjh-q6cm, completing the v2.10.0 fix GHSA-wmqp-mjqx-wrvr).
- Fetch server 2027.1.1 security fix: a Windows spelling of a path no longer gets past robots.txt. Spellings such as `/private./page` or `/private.txt::$DATA` are normalized before the rules are matched, short names such as `/PRIVAT~1` are checked against the names they could stand for, and matching ignores case, so `Disallow: /private` refuses `/Private` too. The check can refuse some pages the rules allow, and it applies only to fetches the model starts (GHSA-787h-3pcj-2q7j).
- Fetch also refuses a URL that is not http or https up front.
- Git server fixes: git_show shows a merge commit as a merge, git_show names a submodule path, commits work from an index holding a non-UTF-8 path, git_log reads a plain date as the whole day, git_diff can be limited to paths (new feature), and git_create_branch refuses `refs/heads/<existing>`.
- Memory server 2.2.5: search_nodes matches sigma whatever its form.
- Unchanged in this release: server-everything 2.5.1, server-sequential-thinking 2.2.2, mcp-server-time 2026.12.25.

## Upgrade step by step

1. Update the git server to 2027.1.1 first. It carries the credential leak fix.
2. Update the fetch server to 2027.1.1. It carries the robots.txt bypass fix.
3. Update the filesystem server to 3.0.0.
4. Audit every argument your client sends to filesystem tools. Any argument the tool does not declare is now refused, so fix spellings such as `dry_run` to `dryRun`.
5. Check your startup options. One unknown option and the server will not start. Put a directory whose name starts with a dash after `--` or pass it as a path.
6. Test one edit_file dry run with `dryRun` spelled correctly and confirm nothing on disk changed.

## Gotchas and limits

- The stricter robots.txt check in fetch can refuse some pages the rules allow. It applies only to fetches the model starts.
- Filesystem 3.0.0 is a breaking release: clients that send extra arguments or unknown startup options will fail loudly instead of being ignored.
- The release notes publish no benchmark scores, so judge the release on the behavior changes, not on speed claims.

## Sources

- Official release notes: https://github.com/modelcontextprotocol/servers/releases/tag/v2.11.0
- Git server advisory: https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-767g-jfjh-q6cm
- Fetch server advisory: https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-787h-3pcj-2q7j
