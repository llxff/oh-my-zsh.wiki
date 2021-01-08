`alias first="awk '{print \}'"`

`alias ffirst="first | sed -n '1!p'"`

`alias second="awk '{print \}'"`

`alias xk="xargs kill -9"`

```
port() {
  lsof -nP -i4TCP: | grep LISTEN | second | xargs ps
}
```

`alias lower="awk '{print tolower(\)}'"`

`alias iex='iex --erl "-kernel shell_history enabled"'`