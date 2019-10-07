1. TASK: IntChecker.Run.lua - create multi string BSD format hash file for file list or directory tree.
    _STATUS: Started 28.09.2019 - work in progress, status - internal experimental concept draft_ 

released function for selected/not selected file list in to some folder:

![example](https://b.radikal.ru/b28/1910/50/e2d798210e21.png)

other work in progress...

[**IntChecker.Run.lua v1.5.0**](https://github.com/lazyhamster/IntChecker/issues/18)

Added in to [**v1.6.0**](https://github.com/VictorVG/PLG/releases/tag/IntCheckerLua-160) - calculation of hashes for a user-specified file or directory tree.

![IntChecker.Run.lua v1.6.0 example](https://b.radikal.ru/b10/1910/ad/c22d39f83e01.png)

The wizard displays a request for the path to an arbitrary file or directory outside the panel and considers hashes for them. For directories are recursively recurs from the one specified by the user. The format for writing a GNU or BSD UNIX hash file. If possible, eliminate errors by checking the existence of a user-specified file or directory. UNC paths are supported.

***
