Eliza 2 is a CLI tool and cannot be integrated into scripts (yet).
***
Eliza can be run on any operating system! However, there is a special tool available for Linux users. *(Windows, why did you have to use PowerShell???)*
# Installing Eliza
This code shows you how to get Eliza.
```
git clone https://github.com/Gabyface910/eliza
```
It's as easy as that!
# Running Eliza
## Windows
```ps1
python3 eliza\main.py "MODEL_NAME (leave blank for default)"
```
## MacOS/Linux
```bash
chmod -R +x eliza
./eliza/run.sh "MODEL_NAME (leave blank for default)"
```
## Debian Linux
If you happen to have [my mkcmd command](https://github.com/Gabyface910/mkcmd) installed, it's even easier to run Eliza!
```bash
mkcmd eliza
```
Once GNU Nano opens, type this:
```sh
#!/bin/bash

chmod +x ~/eliza/run.sh
./$HOME/eliza/run.sh "$@"
# Don't forget the final \n at the end!

```
Press Ctrl+X, then press Y, and then Enter.
Now you can run:
```bash
eliza "MODEL_NAME (leave blank for default)"
```
***
Have fun!