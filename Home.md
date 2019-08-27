## Welcome to the psiman/psilib documentation!

<img src="https://raw.githubusercontent.com/sn3ksoftware/psiman/master/psiman_logo.png" alt="psiman_logo:Ψ" width="200"/>

current psilib version:
 
![GitHub release (latest SemVer including pre-releases)](https://img.shields.io/github/v/release/sn3ksoftware/psilib?include_prereleases&sort=semver)

As it is written by humans, it is far from perfect.
If there are any problems (typos and the ilk), please let me know so I can fix it.

(More info and documentation will be added over the next few days.)

# About

psilib is a modular json-based package manager backend written in Python 3, and was inspired by @ywangd [proof of concept](https://github.com/ywangd/psiclient).

psiman is the psilib frontend, allowing easy package maintenance from the command-line.

I decided to adapt the existing [spkg for Libterm](https://github.com/sn3ksoftware/sandpkg/tree/testing) code for the PSI implementation, and this is the result. I reused my own code mainly because the original proof of concept used [Pythonista](http://omz-software.com/pythonista/)-specific modules and could not be ported to other platforms.

If you actually found this code useful, then that’s great!
If you want to improve on the code (it’s not that good), then you can clone this repo, and send in a PR with your fixes.

All psiman/psilib code is open-sourced under the MIT License.