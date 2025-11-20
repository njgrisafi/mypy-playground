# BUG

**NOTE: This bugs starts on version `1.16.1` and still exists in version `1.18.2`.**

Step 1.
`uv run dmypy start`

Step 2.
`uv run dmypy check src/`

Step 3.
`uv run dmypy recheck`

Do this until it crashes.

Example crash
```
$ uv run dmypy recheck
Daemon crashed!
Traceback (most recent call last):
  File "mypy/dmypy_server.py", line 237, in serve
  File "mypy/dmypy_server.py", line 286, in run_command
  File "mypy/dmypy_server.py", line 408, in cmd_recheck
  File "mypy/dmypy_server.py", line 629, in fine_grained_increment_follow_imports
  File "mypy/dmypy_server.py", line 768, in find_reachable_changed_modules
KeyError: 'mypy_playground.tests'
```
