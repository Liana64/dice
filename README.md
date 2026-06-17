# dice

lightweight fortune generator that likes to be more ruthless than the standard fortune. meant to supplement fortune.

## use

### installation

```sh
./build.sh                     # builds dist/dice, data embedded
```

copy `dist/dice` anywhere and run it

### installation with nix

```sh
nix run .                      # roll once
nix profile install .          # install `dice`
./bin/dice                     # from a checkout (needs fortune-mod)
```

## to supplement fortune
```sh
if (( RANDOM % 2 )); then fortune; else dice; fi
```

## fortunes

entries in `share/fortune` are separated by `%`
