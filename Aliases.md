```
alias first="awk '{print \$1}'"
alias ffirst="first | sed -n '1!p'"
alias second="awk '{print \$2}'"
alias xk="xargs kill -9"
port() {
  lsof -nP -i4TCP:$1 | grep LISTEN | second | xargs ps
}
alias lower="awk '{print tolower(\$0)}'"
alias iex='iex --erl "-kernel shell_history enabled"'
export PATH="/usr/local/sbin:/Users/llxff/.asdf/installs/rust/nightly/bin:$PATH"
```