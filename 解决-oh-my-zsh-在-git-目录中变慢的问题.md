oh-my-zsh 是一个很棒的终端配置，有很多有用的插件，比如 git 插件，可以在 git 的仓库目录中显示分支信息和当前的状态等，但这也使得在 git 目录中输入命令会出现明显的延时，即使我在 `.zshrc` 文件中把 git 插件去掉，这个插件依然生效，这几乎让我放弃使用 oh-my-zsh。

但现在我找到解决办法了，在 `~/.oh-my-zsh/custom/` 文件夹中加入一个自定义脚本，以 `.zsh` 作为后缀名，比如：`disable_git_info.zsh`.

```
function git_prompt_info() {
  ref=$(git symbolic-ref HEAD 2> /dev/null) || return
  echo "$ZSH_THEME_GIT_PROMPT_PREFIX${ref#refs/heads/}$ZSH_THEME_GIT_PROMPT_SUFFIX"
}
```

如果用默认的主题，会发现提示符的最后少了右括号，可以把 `echo` 语句改为：

`echo "$ZSH_THEME_GIT_PROMPT_PREFIX${ref#refs/heads/}${ZSH_THEME_GIT_PROMPT_CLEAN}${ZSH_THEME_GIT_PROMPT_SUFFIX}"`

> 转载自[ovsoil's blog - 解决 oh-my-zsh 在 git 目录中变慢的问题](http://ovsoil.com/archive/2016-01-20/oh-my-zsh/)