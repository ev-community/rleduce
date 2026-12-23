# rezinator

```sh
Optimize the size of EV Nova plug-in files.
Usage: rezinator [options] file ...
  --rez               force output in .rez format (default if no options specified)
  --ndat              force output in .ndat format
  -r --rleds          optimize rlëDs
  -p --picts          normalize PICTs by rewriting them in a standard format
  -s --16-bit         reduce PICT depth to 16-bit (smaller output)
  -e --encode         encode rlëDs from spïns/shäns with PICTs
  -n --no-dither      don't dither when reducing to 16-bit (applies to -s and -e)
  -t --trim           allow rlëD frame height trimming (not recommended)
  -o --output <path>  set output file/directory
  -v --verbose        enable verbose output
```

## Building

```sh
cmake .
make
```