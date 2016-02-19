## File path

tcl file: `SWiFi*.tcl` (in the top directory of the project)

C++ files: `ns-2.35/apps/swifi.{cc,h}`

## Build

### Fresh start (First time)

```
./install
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

Then a new `Makefile` should be generated. Next, run
```
make
```
and pray for a successful build.