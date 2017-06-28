Startup -> Environment
```
set LANG=zh_CN.UTF-8
chcp 65001
```
`vendor\clink.lua`

`λ` -> `$`

```
local time = os.date("%Y-%m-%d", os.time())
local cmder_prompt = "\x1b[1;34;40m[{time}] \x1b[1;32;40m{cwd} {git}{hg} \n\x1b[1;31;40m{lamb} \x1b[0m"
cmder_prompt = string.gsub(cmder_prompt, "{time}", time)
```
