**Create New Session:** \
`tmux`

_(start long-running-process in session -> after running `tmux` you are already in the new session)_

***

**Access Running Session:** \
`tmux attach-session -t <session-name>`

**Leave Session: (without closing it)**
1. `ctrl + b`
2. `d`

**Close Session:**
1. `ctrl + b`
2. `x`
3. `y`

***

**List All Running Sessions:** \
`tmux list-sessions`