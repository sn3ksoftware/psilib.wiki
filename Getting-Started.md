# Prerequisites 

Since psilib/psiman is written in Python, it requires Python 3.6+ and the 3.6+ stdlib(standard library).
Most dependencies for psiman are already bundled within the psilib backend itself.
The only 3rd-party package you need to install is [requests](https://pypi.org/project/requests/), which is already pre-installed within [Pythonista](http://omz-software.com/pythonista/) and [Libterm](https://github.com/ColdGrub1384/LibTerm).
If not already installed, install with `pip install requests`. Try `pip3` instead if pip does not work.

## Note on Pythonista Support:
A command-line interface called [StaSh](https://github.com/ywangd/stash) is required to run psiman.
Install with `import requests as r; exec(r.get('https://bit.ly/get-stash').text)`.

# Installation
## *nix In A Sandbox (Libterm, Pythonista)
If you are using Pythonista, run `launch_stash.py` to launch a terminal first.

Run these commands:
```
curl -o install.py https://raw.githubusercontent.com/sn3ksoftware/psilib/master/install.py
python install.py
```
If you only want to install psilib, run `python install.py -m` instead.

Configuration files are, by default, stored at `~/Documents/.psicfg`.

# P.S
Only Pythonista and Libterm are supported right now. It would not be _that_ hard to add a scheme to install psiman/psilib to Linux/GNU or *nix platforms, but I would maybe do that later on when psicli/psilib is more stable.