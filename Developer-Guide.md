## File path

tcl file: `SWiFi*.tcl` (in the top directory of the project)

C++ files: `ns-2.35/apps/swifi.{cc,h}`

## Build

### Fresh start (First time)

```
./install
```
After the installation completes, we need to edit `~/.bashrc` and include the required envirionment variables.
```
# LD_LIBRARY_PATH
OTCL_LIB=/_your_ns2_directory_/S-WiFi/otcl-1.14
NS2_LIB=/_your_ns2_directory_/S-WiFi/lib
X11_LIB=/usr/X11R6/lib
USR_LOCAL_LIB=/usr/local/lib
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$OTCL_LIB:$NS2_LIB:$X11_LIB:$USR_LOCAL_LIB
# TCL_LIBRARY
TCL_LIB=/_your_ns2_directory_/S-WiFi/tcl8.5.10/library
USR_LIB=/usr/lib
export TCL_LIBRARY=$TCL_LIB:$USR_LIB
# PATH
XGRAPH=/_your_ns2_directory_/S-WiFi/bin:/_your_ns2_directory_/S-WiFi/tcl8.5.10/unix:/_your_ns2_directory_/S-WiFi/tk8.5.10/unix
#the above two lines beginning from xgraph and ending with unix should come on the same line
NS=/_your_ns2_directory_/S-WiFi/ns-2.35/ 
NAM=/_your_ns2_directory_/S-WiFi/nam-1.15/ 
PATH=$PATH:$XGRAPH:$NS:$NAM
```
### Afterwards

We only need to rebuild the ns application if we only update the C++ files of our application.

```
cd ns-2.35
```

If `Makefile` was there, you might want to clean the previous build.
```
make distclean
```
(This should be optional in most cases. However, if something weird seems happening, you can use it to remove all temporary files and start a new build of ns.)

If `Makefile.in` etc are modified after your last build, `./configure` is necessary:
```
./configure
```
Otherwise you can omit this step.

If there is an error message saying "Installation of tcl seems incomplete or can't be found automatically," then you may try the following
```
./configure --with-tcl-ver=8.5
```
Then a new `Makefile` should be generated. Next, run
```
make
```
and pray for a successful build.