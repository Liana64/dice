# dice

lightweight fortune generator that likes to be more ruthless than the standard fortune. meant to supplement fortune.

## use

**Installation**
```sh
nix run .                      # roll once
nix profile install .          # install `dice`
./bin/dice                     # from a checkout (needs fortune-mod)
```

**Random split**
```sh
if (( RANDOM % 2 )); then fortune; else dice; fi
```

### without nix

```sh
./build.sh                     # builds dist/dice, data embedded
```

copy `dist/dice` anywhere and run it

## fortunes

entries in `share/fortune` are separated by `%`
