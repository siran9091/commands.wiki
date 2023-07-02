Linus commands wiki!

Two ways:

lsof -i :port -S
netstat -a | grep port
You can do [man lsof](https://linux.die.net/man/8/lsof) or [man netstat](http://linux.die.net/man/8/netstat) for the needed info. Replace port by the port number you want to search for.
