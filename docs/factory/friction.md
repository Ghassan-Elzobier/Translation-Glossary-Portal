# Friction log

What slowed an agent or the owner down, or let a mistake through, in this client
project. One line each, added in the same pull request as the work, by whoever hit
it. Lines that would help every client project go back to the template too.
Short and factual: never the client's data or names.

Format: `- YYYY-MM-DD · area · what happened · what would have prevented it (guess)`

## Open

- 2026-12-03 · ship · a security fix pushed to the branch of #1 after the owner had merged it never reached main, and nothing said so: the push succeeded, no open pull request showed it, and main kept the open redirect · `/ship` checks the pull request is still open before pushing a follow-up (`gh api repos/{owner}/{repo}/pulls/N --jq .state`), and opens a new one from main when it has merged; worth adding to the template's skill too

## Done

- 2026-12-02 · ci · Integration failed three tries in a row at "Start Supabase" with "address already in use" on 57424 and then 57422: the stack's ports sit inside Linux's range for outgoing connections (32768-60999), so a port npm or a Docker pull had just used stayed taken for about a minute and every 5-second retry failed too · CI reserves the ports in supabase/config.toml before anything connects (net.ipv4.ip_local_reserved_ports); the portal's 554xx block has the same exposure

- 2026-11-27 · guard · `npm run guard` died with a stack trace in a fresh clone, because `origin/main` had not been fetched · the guard now names the missing ref and the fetch command (copied from the template on 2026-12-02)
- 2026-12-02 · review · without the `CLAUDE_CODE_OAUTH_TOKEN` secret, the Claude review failed on #1 and its note said only that "the review gave no answer" · the review now checks for the token first, and the note names the missing secret and how to add it (from the template)
- 2026-12-02 · ci · a pull request opened with labels starts a Guard run per event, and the concurrency group cancelled all but one, leaving cancelled checks (seen in the portal) · the guard has no concurrency group now (from the template)
