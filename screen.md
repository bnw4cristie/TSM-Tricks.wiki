Due to the [HowToGeek](https://www.howtogeek.com/662422/how-to-use-linuxs-screen-command/) 
- The Linux screen command is a versatile tool that allows you to run terminal applications in the background and switch back to them when needed.
- It supports split-screen displays and can be used over SSH connections, even after disconnecting and reconnecting.
- With screen, you can create new windows, run multiple processes, detach and reattach sessions, and share sessions between multiple users in real-time.

The main use cases in the scope of *IBM Storage Protect (ISP)* aka *IBM Tivoli Storage Manager (TSM)* are
- running the server in a *console mode*, so you can attach to it in the case of problems errors *AND* can see the *last activity before it has crashed*
- doing long term operations with no need to be connection all the time
- doing interrupt-less operations if the connection is weak.

## Basics (simplified)
### Start a screen session
Starting a screen session is quite simple: issue `screen` to your shell and it start *without* executing a new login.
### Start a named screen session
Typically `screen` creates a numeric session ID which you need to reattach ... and remember to keep several sessions apart.

Using a given *Session Name* makes this much easier:

`screen -S <Session Name>`

### disconnect a session
When you're inside a screen session, you can disconnect (better call it *de-attach*) from it by issuing:
`<CTRL>+<a> <d>` to detach from current session

### reattach to a session
Reattaching to a session needs it *session id* or *session name*:
`screen -r <session id>` or `screen -r <session name>`

if you`re uncertain which names / ids are available you can easily list them
`screen ls`

**HINT**: It's not necessary to enter the whole sessions id, just these digits that make it unique.

**ADVISE**: to make sure other there are no further connections active (e.g. after your LAN connection broke) use the `-d` option to *detach* all other connections.

## Use Case *Running a TSM Server inside a screen session*
The best way to start a TSM server is using the `rc.dsmserv` script from the server's installation folder. As it takes some options, you should store it in separated script which you then call when starting the screen:

1) TBD![Under Construction](https://github.com/bnw4cristie/TSM-Tricks/blob/main/Wiki-Pictures/Under-Construction-PNG.xs.png)
