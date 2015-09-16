#### 1. Start eclipse IDE <br>
Run a remote X11 application, e.g. [X-Win32] (https://github.com/drjod/ogs_kb1/wiki/Remote-X-to-RZ-linux-cluster-from-windows). Set compiler paths and start eclipse by typing
```
module load intel1502
module load eclipse
eclipse
```
You can take the default workspace.
#### 2. Generate project:
Open on toolbar File>New>Makefile Project with Existing Code: <br>
![project](https://cloud.githubusercontent.com/assets/12182426/9907809/1d93c00a-5c91-11e5-8988-900bbef5d3e2.png)
Provide path to build files and select Intel toolchain: <br>
![import](https://cloud.githubusercontent.com/assets/12182426/9907778/f973f35c-5c90-11e5-8229-4073a5d55774.png)
#### 3. Create debug configuration:
You can gererate binaries by using the script compileInKiel.sh in the [tUnix-repository](https://github.com/drjod/tUNIX). <br>
Now, open on toolbar Run>Debug Configurations. Select binaries via C/C++ Application>New_configuration: 
![config](https://cloud.githubusercontent.com/assets/12182426/9907828/3388edfe-5c91-11e5-84b9-1e667b91f75e.png)
Click Apply. After this is complete, you can start debugging via Run>Debug on the toolbar.