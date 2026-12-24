# FailStation — LUAEXEC

![Category](https://img.shields.io/badge/RESEARCH-FAILSTATION-red?style=for-the-badge) ![Python](https://img.shields.io/badge/PYTHON-3.9%2B-green?style=for-the-badge&logo=python&logoColor=white) ![Author](https://img.shields.io/badge/AUTHOR-PEDRO%20ARAIZ%20(ARAIZCORP)-1f2937?style=for-the-badge) [![Stars](https://img.shields.io/github/stars/araizcorp/FailStation-LUAEXEC?style=for-the-badge&color=gold)](https://github.com/araizcorp/FailStation-LUAEXEC/stargazers)


**Repository:** `FailStation-LUAEXEC`

Command executor against the FailStation Cloud Save Service (`fsn`). It builds a binary
FSSV save whose chunk `05` (profile config) is executed as embedded Lua, wrapping the
command in `io.popen` and exfiltrating its output through the validator's reflected
`error()` message (HTTP 400). A leading newline skips the validator's prefixed comment
line, and the body is space-padded to the accepted script length.

```bash
python3 lua_exec.py 'id'
python3 lua_exec.py 'cat /proc/<pid>/environ | tr "\0" "\n"'
```

Resulting code runs as the `fsn` service account (`www-data`). Useful whenever a game
save / config validator evaluates Lua without a sandbox. For authorised testing only.

## Evidence

![lua_exec in action](evidencias/06-lua-revshell-intento.png)

![credentials recovered through lua_exec](evidencias/07-creds-db-environ.png)

---
Part of [AraizCorp](https://github.com/araizcorp) security research — if the tool worked for you, leave a star on the corresponding repo.

---

> ⭐ **If this tool helped you, please leave a Star on [FailStation-LUAEXEC](https://github.com/araizcorp/FailStation-LUAEXEC)!**
