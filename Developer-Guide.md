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
./configure
make
```