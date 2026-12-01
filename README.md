# bidama-seimei

seimei (生命): cellular automata — Rule 110, Conway's Life

seimei (生命): a blue bidama: cellular automata — Rule 110, Conway's Life

## Use

In a project's Bluefile:

```
source("bidama-seimei", "github:pleme-io/bidama-seimei", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("seimei", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/seimei/seimei.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/seimei` with its history.
