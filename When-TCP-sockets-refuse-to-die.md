The TCP sockets which we thought should have been closed were lingering around. We realized we don't really understand when TCP sockets are supposed to time out!

![](https://upload.wikimedia.org/wikipedia/commons/f/f6/Tcp_state_diagram_fixed_new.svg)

linger: 질질 끌다.
https://blog.cloudflare.com/when-tcp-sockets-refuse-to-die/