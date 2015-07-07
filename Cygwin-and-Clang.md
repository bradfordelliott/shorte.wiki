The latest cygclang.dll that comes with Cygwin appears to be quite buggy and crashes under the 64 bit installs. Dropping back to the 32 bit version of Cygwin seems to resolve the problem but I need to make sure to re-base _cairo_access.dll to get subprocess to work properly:

1. launch command shell
2. cd C:\cygwin\bin
3. dash
4. /usr/bin/rebaseall -T ~/rebaselist.txt

Where rebaselist.txt contains:

    /cygdrive/c/usr/work/github/shorte/src/libs/_cairo_access.dll