If your datapack creates scoreboards, the following directory structure should exist:

```yml
Datapack/
├─ pack.mcmeta
└─ data/
   └─ <namespace>/
      └─ function/
         └─ scoreboard/
            ├─ add.mcfunction
            └─ remove.mcfunction
```

- `<namespace>:scoreboard/add` This function should be called by the `#minecraft:load.json` when the datapack is started. All scoreboards are created in this file and initial values are set for the scoreboards.
- `<namespace>:scoreboard/remove` This function should be called by the [`<namespace>:uninstall`](../wiki/Naming-Conventions-&-Recommendations#uninstall-or-removal) function when the datapack is removed. In this file, all scoreboards that were previously created are removed so that no artifacts are left behind.