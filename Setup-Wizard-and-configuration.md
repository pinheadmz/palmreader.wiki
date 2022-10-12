<img width="1551" alt="Screen Shot 2022-10-12 at 6 19 08 PM" src="https://user-images.githubusercontent.com/2084648/195458528-2561f87a-a27d-4c43-bed8-d6fbac128730.png">

# Terminal UI

The setup wizard is a terminal UI with basic options for configuring hsd. Use your keyboard or mouse to configure and launch Palm Reader.

# Bypass wizard with command-line flags

You can skip the setup wizard and run Palm Reader with your options, including extra flags for hsd directly.

Current options:

```
 m/r    Main / Regtest
 d/b/o  Default hsd path / Bob Wallet path / Other [path]
 s/f    SPV / Full node
```

## npm exec examples:

```
# Full node, default data directory (~/.hsd), mainnet
npm exec palmreader -- -fdm
```

```
# SPV node, Bob Wallet data directory, mainnet
npm exec palmreader -- -sbm
```

## local installation examples:

```
# Full node, default data directory (~/.hsd), mainnet
./bin/palmreader -fdm
```

```
# SPV node, Bob Wallet data directory, mainnet
./bin/palmreader -sbm
```

