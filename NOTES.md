# Notes


## Reverse Engineering with `jq`

[Online Manual](https://jqlang.org/manual/)

```sh
$ cd ~/.local/share/PrismLauncher/instances/"bozocraft 2"/
$ cd minecraft/figura/avatars/BikkieBear/
$ jq '.' model.bbmodel | bat -l json
$ jq 'keys' model.bbmodel
$ jq '.elements[0] | keys' model.bbmodel
$ jq '.elements[] | select(.type == "mesh")' model.bbmodel | bat -l json
```


## Generating
need to generate uuids[^wp]

filesize matters
use cube type if it's more efficient than mesh


[^wp]: Wikipedia: [Universally Unique Identifier](https://en.wikipedia.org/wiki/Universally_unique_identifier)
