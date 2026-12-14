# Contribution log

Work by the scheduled contribution routine on harshrawat-14/optics-framework.
Nothing here has been raised as a PR. Harsh reviews each branch and opens the PR himself.

## Summary

| Date (UTC) | Issue | Branch | Status |
|---|---|---|---|
| 2026-12-14 | none | none | NO SUITABLE ISSUE |
| 2026-12-13 | none | none | NO SUITABLE ISSUE |
| 2026-12-13 | none | none | NO SUITABLE ISSUE |
| 2026-12-12 | none | none | NO SUITABLE ISSUE |
| 2026-12-12 | none | none | NO SUITABLE ISSUE |
| 2026-12-11 | [#2139](https://github.com/mozarkai/optics-framework/issues/2139) | `fix/2139-completion-git-bash` | READY FOR REVIEW |
| 2026-12-11 | [#2021](https://github.com/mozarkai/optics-framework/issues/2021) | `fix/2021-session-env-variables` | READY FOR REVIEW |

---

## 2026-12-14 ~03:30 UTC run: no issue picked

**Status:** NO SUITABLE ISSUE

**Setup:** the fork's `main` already matched `upstream/main` (`47ab6021`), so the push was a no-op. No branch was created and no code was changed.

**Access note:** the GitHub REST API is still refused for `mozarkai/optics-framework`, so issues and PRs were read from github.com's public web pages.

**What was checked:** open issues page 1 and the newest PRs (#2133 to #2170). Five issues are new since the last run, and each already has an open PR from its reporter:
- #2160 Swipe By Percentage on chrome measures a sideways swipe against the height: PR #2162
- #2161 Value-free Appium locator quotes the reading through a container description: PR #2163
- #2164 Press Keycode on chrome passes for an unknown key name: PR #2169
- #2165 chrome allowed_origins refuses an internationalized domain: PR #2168
- #2166 Chrome Bridge never starts on Windows from a non-ASCII path: PR #2167

The rest of page 1 is unchanged and covered as the earlier entries describe. #2170 (audio) is a feature PR that matches #2104.

**Note for Harsh:** this is the fifth run in a row with nothing to take. To get useful output, name an issue in this log or change the routine's prompt.

---

## 2026-12-13 ~15:30 UTC run: no issue picked

**Status:** NO SUITABLE ISSUE

**Setup:** the fork's `main` was fast-forwarded to `upstream/main` (`c960403c..47ab6021`, including the merged #2155 dead-code cleanup) and pushed. No branch was created and no code was changed.

**Access note:** the GitHub REST API is still refused for `mozarkai/optics-framework` (add_repo grants anonymous git reads only), so issues and PRs were read from github.com's public web pages.

**What was checked:** open issues page 1 (454 open) and the newest PRs (#2125 to #2159). Two issues are new since the morning run:
- **#2158** "Bluetooth setup crashes on a superscript digit in screen dimensions": the reporter said they would fix it and opened **PR #2159** "fix(configure): retry invalid Bluetooth screen dimensions". Skipped.
- **#2157** "feat(samples): document a local WebRouter Chromium session with Playwright": a sample request from the WebRouter maintainer, who offered to contribute it. It also depends on an external tool. Skipped.
- The rest of page 1 is unchanged and covered as the earlier entries describe.

**Note for Harsh:** this is the fourth run in a row with nothing to take, because every new upstream bug arrives with its reporter's PR. Unless you name an issue here or change the routine's prompt (for example to allow locally found bugs or roadmap items), later runs will most likely log the same result.

---

## 2026-12-13 ~03:30 UTC run: no issue picked

**Status:** NO SUITABLE ISSUE

**Setup:** upstream was added as a remote and fetched. The fork's `main` already matched `upstream/main` (`c960403c`), so the push was a no-op. No branch was created and no code was changed.

**Access note:** the GitHub REST API is still refused for `mozarkai/optics-framework` in this session, so issues and PRs were read from github.com's public web pages again.

**What was checked:**
- Open issues page 1 (452 open). The only issue new since the last run is **#2153** "optics doctor misses a Chromium headless-shell-only install". Its reporter said they would fix it and has already opened **PR #2154** "fix(doctor): recognize Chromium headless shell installs". Skipped.
- The rest of page 1 is unchanged and covered as the 2026-12-12 entries describe. The newest PRs (#2141 to #2156) confirm that: for example #2140 is covered by #2141, #2135 by #2150, #2128 by #2131 and #2156, #2127 by #2133, #2124 by #2125, and #2116 by #2129.

**Note for Harsh:** this is the third run in a row with nothing to take. Each new upstream bug arrives together with its reporter's PR. To get useful output from this routine, add a specific issue number to this log, or change the routine so it can work from bugs found locally or from the roadmap.

---

## 2026-12-12 ~UTC evening run: no issue picked

**Status:** NO SUITABLE ISSUE

**Setup:** the fork's `main` was fast-forwarded to `upstream/main` (`f54874d8..c960403c`) and pushed. No branch was created and no code was changed.

**Access note:** this session could not use the GitHub REST API for `mozarkai/optics-framework`. The fork is attached under the same repository name, so upstream could not be attached as well. Issues and PRs were read from github.com's public web pages instead.

**What was checked:**
- Page 1 of open issues (#2140 to #2063) has not changed since the morning run, and each issue there is still covered as that entry describes.
- Following the morning note, this run started from older issues: open-issue pages 6 and 7 (#1784 to #1624) and page 4 of open issues with "fix" in the title (#1597 to #1488).
- Every bug-shaped issue with no comments turned out to have an open PR already: #1779 (#1780), #1770 (#1757), #1769 (#1756), #1727 (#1729), #1719 (#1720), #1690 (#1605), #1677 (#1678), #1668 (#1670), #1649 (#1650), #1636 (#1637), #1597 (#1599), #1592 (#1593), #1574 (#1575), #1564 (#1820), #1560 (#1563), #1553 (#1554), #1551 (#1552), #1549 (#1550), #1523 (#1607), #1503 (#1508), and #1502 (#1507).
- The rest are features or extensions, need real devices, Electron, Selenium Grid or TV hardware, or are under discussion.

**Note for Harsh:** the backlog is saturated down to about #1490. Almost every upstream bug issue is filed together with its own PR. Unless you add a specific issue number to this log for the routine to take, later runs will most likely find nothing either. You could also point the routine at the roadmap or at bugs found locally instead of at the issue list.

---

## 2026-12-12 ~UTC morning run: no issue picked

**Status:** NO SUITABLE ISSUE

**Setup:** the fork's `main` was fast-forwarded to `upstream/main` (`62b740bb..f54874d8`) and pushed. No branch was created and no code was changed.

**What was checked:** every open upstream issue from #2140 down to about #1856 (the first four pages of the 451 open issues), against the first seven pages of open PRs and each issue's own page. None qualified:
- **Open PR already fixes it** (the usual pattern is the reporter opening PR N+1 right after issue N): #2140 (#2141), #2121 (#2122), #2111 (#2112), #2109 (#2110), #2106 (#2107), #2105 (#2118), #2097 (#2098), #2094 (#2096), #2093 (#2095), #2084 (#2085), #2075 (#2076), #2066 (#2067), #2064 (#2065), #2063 (#2068), #2062 (#2074 / #2070), #2061 (#2071), #2057 (#2058), #2056 (#2087), #2054 (#2055), #2048 to #2043 (#2049 to #2053), #2041, #2037, #2035, #2033, #2031 (#2032), #2029 (#2030), #2026, #2022, #2016, #2015, #2013, #2010, #2007 (#2008), #2006 (#2012), #2003 (#2004), #2001 (#2002), #1999 (#2000), #1997 (#1998), #1995 (#1996), #1993 (#1994), #1989 (#1516 / #1992), #1986 (#1987), #1984 (#1985), #1982 (#1983), #1972, #1968, #1966, #1959, #1955 (#1958), #1950 (#1952), #1949 (#1951), #1946 (#1948), #1941 (#1942), #1940 (#1943), #1937, #1933, #1931, #1927, #1925, and #1905 to #1856 (#1906 to #1859).
- **Superseded by another PR:** #2079 (maintainer closed #2080 in favour of #1090).
- **Waiting on a maintainer to choose an approach, with the reporter offering to implement it:** #2135 (Appium partial XPath match) and #2136 (Invoke API failing on 5xx by default, a behaviour change).
- **Features, redesigns, or work that needs real devices or paid services:** #2134, #2128, #2127, #2124, #2116, #2115, #2104, #2039, #2014, #1884, #1873.
- **Already done by this routine:** #2139 and #2021 (see below).

**Note for Harsh:** upstream's open-issue backlog is effectively saturated. Nearly every bug gets a PR from its reporter within minutes. Later runs should start from older issues (below #1856) or from the roadmap page, and still check for a PR first. If you know of an issue you'd like this routine to pick up, adding it to this log would let the next run go straight to it.

---

## 2026-12-11 ~15:40 UTC: #2139

**Issue:** [#2139 fix(completion): on Windows Git Bash, `optics completion` writes a .bashrc line bash cannot read, and stops with EOFError when stdin is NUL](https://github.com/mozarkai/optics-framework/issues/2139)

**Status:** READY FOR REVIEW

**Branch:** `fix/2139-completion-git-bash` (commit `526a9880`)
**Compare:** https://github.com/mozarkai/optics-framework/compare/main...harshrawat-14:optics-framework:fix/2139-completion-git-bash

**Root cause:** `update_shell_rc` in `optics_framework/helper/autocompletion.py` built the `source` line from the native `Path`. On Windows that gives `C:\Users\...\optics_completion.sh`, and Git Bash reads those backslashes as escapes. On Windows, stdin redirected from NUL also reports `isatty()` as True, so `Confirm.ask` read EOF and the `EOFError` reached the CLI as "Unexpected error".

**What changed (one file):** `optics_framework/helper/autocompletion.py`
- The source line is now built once, after the shell check, from `completion_file.as_posix()`. On Windows that is `C:/Users/...`, which Git Bash reads. On Linux and macOS the line is byte-for-byte what it was before.
- A new private `_confirmed()` wraps `Confirm.ask`. On EOF it ends the prompt line and returns False, so the rc file is left alone and the manual line is printed, the same as for a non-TTY stdin.
- The docstring now mentions EOF.

**Architecture unaffected:** the only caller, `AutocompletionCommand.execute` in `cli.py`, is unchanged. The function signature is the same, and there is no new module or dependency. This mirrors how `quickstart.py` already catches `EOFError` around a rich prompt.

**Tests added (`tests/units/helpers/test_autocompletion.py`):**
- `test_bashrc_sources_the_script_by_a_path_bash_can_read` answers yes. It checks that the appended line is the forward-slash path with no backslash, and that a second run reports "already enabled" and leaves `.bashrc` unchanged. The backslash part only bites on Windows, where `tmp_path` has backslashes; the upstream CI matrix includes windows-latest.
- `test_no_answer_prints_the_source_line_and_leaves_the_rc_file_untouched` is parametrized for non-TTY stdin and for a TTY that hits EOF.
- Also checked by hand on a real pty with stdin at EOF (`script ... < /dev/null`). On main it fails with `EOFError`. On the branch it prints the prompt, a newline, then the manual line, and the rc file is untouched.

**Full suite** (extras appium, selenium, playwright, mcp, metrics, tn3270, ble; 1456 tests). The main-code run used the branch's test tree, so the new tests ran against main too:
- branch: 15 failed, 3 errors.
- main code: the same 15 failed and 3 errors, plus the new EOF test (DID NOT handle EOF). That confirms the reproduction.
- No new failures. The shared ones are environmental, as in the #2021 entry: Selenium integration (no server), the tn3270 TLS e2e test, the Selenium params of `test_typed_password` and `test_web_gestures`, and 3 collection errors from the missing `httpx`.

**Lint:** pre-commit on the changed files passes (ruff, ruff-tests, test quality, layer order, sonar, bandit, whitespace, gitleaks). `cz check` passes on the commit.

**Double-check before raising the PR:**
1. Not run on real Windows. The `as_posix()` conversion is standard pathlib behaviour, and the upstream Windows CI will exercise the new test.
2. A Windows user who already has the old backslash line gets no cleanup. The new line differs, so a second `optics completion` appends the working line, but the old broken line stays and still prints its error until it is removed by hand. That may be worth a note in the PR.
3. A home path containing spaces is still not quoted. That was already true on every OS before this change, and quoting would change the duplicate detection for existing users, so it is out of scope.
4. The commit carries no AI co-author trailer, because CLAUDE.md forbids one.

**Suggested PR title:** `fix(completion): write a bash-readable source path and treat EOF as no answer (#2139)`

**Suggested PR description:**
> Fixes #2139.
>
> - The `source` line written to `~/.bashrc`/`~/.zshrc`, and the one printed for manual setup, now uses the path's forward-slash form (`C:/Users/<you>/.optics/optics_completion.sh`), which Git Bash reads. Linux and macOS lines are unchanged.
> - EOF at the consent prompt (Windows reports stdin from NUL as a terminal) now counts as no answer: the rc file is left untouched and the manual line is printed, as for a non-TTY stdin, instead of stopping with `EOFError`.
>
> Tests: `tests/units/helpers/test_autocompletion.py` covers the appended line, the duplicate check, and the non-TTY and EOF paths.

---

## 2026-12-11 ~06:30 UTC: #2021

**Issue:** [#2021 fix: a generated suite ignores a TEST_SESSION_ENV_VARIABLES that is not a JSON object and runs on the default config](https://github.com/mozarkai/optics-framework/issues/2021)

**Status:** READY FOR REVIEW

**Branch:** `fix/2021-session-env-variables` (commit `02b4e5a8`)
**Compare:** https://github.com/mozarkai/optics-framework/compare/main...harshrawat-14:optics-framework:fix/2021-session-env-variables

**Root cause:** `load_config` in `optics_framework/common/utils.py` wrapped `json.loads` in a broad `except Exception`. It also returned the default config when the value was not a dict, and logged both cases at INFO on `internal_logger`, which the console does not show. As a result, a generated pytest suite whose `TEST_SESSION_ENV_VARIABLES` held a trailing comma, a JSON array or `key=value` text silently ran on the generated defaults.

**What changed:**
- `optics_framework/common/utils.py`: `load_config` now raises `OpticsError(E0501)` in two cases. For a value that is not JSON, the message is "TEST_SESSION_ENV_VARIABLES is not JSON", with the `JSONDecodeError` passed as `cause=`, so the summary adds only its position text. For JSON that is not an object, the message is "...is not a JSON object: it holds a list". The value itself is never included. An unset or empty variable still returns the config unchanged.
- `tests/units/helpers/test_generate.py`: one parametrized test covers a trailing comma, a JSON array and `key=value` text. It runs the generated suite's config prefix as the existing tests do, checks E0501, checks the message names the variable and the problem, checks the secret value is not in the message, and checks that an empty variable leaves the config unchanged.

**Architecture unaffected:** this is the same function with the same signature, and its only caller is the code template in `helper/generate.py`. There is no new module, dependency or public API. It follows CLAUDE.md's rule of passing `cause=` rather than putting `{e}` in the message.

**Tests and lint:**
- The new test failed on main (3/3 parametrizations: DID NOT RAISE) and passes on the branch. All of `tests/units/helpers/test_generate.py` passes.
- Full suite, run with the extras appium, selenium, playwright, mcp, metrics, tn3270 and ble (no vision or robot extras installed):
  - main: 15 failed, 3 collection errors.
  - branch: the same 15 failed and 3 errors, plus `test_playwright_journey.py::test_a_journey_moves_between_windows[chromium]`. That test passed 3/3 when rerun alone on the branch. It is unrelated: the two suites ran at the same time, and it does not reach `load_config`.
  - All 15 shared failures are environmental: Selenium integration tests (no Selenium server), the tn3270 TLS e2e test, and the Selenium params of `test_typed_password` and `test_web_gestures`.
  - The 3 collection errors (`test_devices_serve`, `test_workspace_stream`, `test_api_callers`) import `httpx`, which the lockfile does not install (it has `httpx2`).
  - The project's pytest config hides the pass-count summary line, so the comparison is failure sets, not totals. The branch adds 3 test cases.
- pre-commit on the changed files passes: ruff, ruff (tests), test quality, layer order, sonar rules, bandit, whitespace, gitleaks, and commitizen on the commit.

**Double-check before raising the PR:**
1. Open upstream PR #2020 (for #1878) rewrites the same `load_config` body: it adds `parse_json` and catches only `JSONDecodeError`. Whichever merges second will need a small rebase. The behaviours combine cleanly: keep `parse_json(...)` and replace its log-and-return branches with these two raises.
2. The issue asks whether generated Robot suites should read the variable. They don't call `load_config`, and this branch leaves that alone.
3. A variable that holds only whitespace now counts as set but unusable (E0501), not as empty. That matches the issue's wording ("set but unusable").
4. The commit carries no AI co-author trailer, because CLAUDE.md forbids one.

**Suggested PR title:** `fix(generate): stop a suite whose TEST_SESSION_ENV_VARIABLES is not a JSON object (#2021)`

**Suggested PR description:**
> Fixes #2021.
>
> `load_config` swallowed every parse error and a non-object value, logging them at INFO, so a generated pytest suite whose `TEST_SESSION_ENV_VARIABLES` held a trailing comma, a JSON array or `key=value` text ran on its default config, and a CI job that picks its device or hub through the variable could pass against the wrong target.
>
> A set but unusable variable now stops the suite at config load with `E0501`, naming the variable and the problem ("is not JSON: Illegal trailing comma … line 1 column 13", "is not a JSON object: it holds a list") and never its value. An unset or empty variable still leaves the config unchanged.
>
> Tests: a parametrized case in `tests/units/helpers/test_generate.py` runs the generated config prefix for each bad value and for an empty one.
