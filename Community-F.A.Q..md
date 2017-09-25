This is the place where questions and answers (if available) are yet included in the officially distributed F.A.Q..  
Feel free to add new questions here.

## The build failed with `/usr/bin/install: target '<fraction of directory name>/debian/<...>' is not a directory` and `Makefile:<lineno.>: recipe for target 'install-binPROGRAMS' failed`
Currently due to build system's restriction build will likely fail if the **path of the source code contains spaces or single quotes**, Refer issue #84 for more info.