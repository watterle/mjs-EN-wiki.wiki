# Advanced concepts

## Tools

### Mod types

Resource packs, JS extensions, tools.

### Description file

It uses JSON language to describe the mod.
### Metadata

Shown below：

```typescript
export interface Metadata {
  id: string
  version: string
  name?: string
  author?: string | string[]
  description?: string
  preview?: string
  dependencies?: { [key: string]: string }
}
```

Only ID and version are mandatory. Full list here:

| Field         | Format restriction            | Description                                                               |
| ------------ | ------------------- | ------------------------------------------------------------------ |
| id           | `/^[_a-zA-Z0-9]+$/` | mod name，**must be the same as folder name**                   |
| version      | `semver`            | version of the mod (tl;dr x.x.x numbers), [more](https://semver.org/) |
| name         | none                  | mod name in mjs                                                             |
| author       | none                  | author name，with `string[]` you can cite more                               |
| description  | none                  | description                                                         |
| preview      | none                  | Preview image, default is `preview.png` **（note：`1.x` for `jpg`）**          |
| dependencies | see below                | prevent it to run if it doesn't have the dependencies                                     |

### JSON 

### Dependency

MJS+ checks for dependencies before running. Example:
```jsonc

  "dependencies": {
    "majsoul_plus": "^2.0.0" // from 2.0.0 and up
  }
```
### Load order

MJS+ loads in order of selection, if there are conflicts, the latter overwrites the former.
### Check order

Brief check order explanation：

1. Check if ID is consistent with `/^[_a-zA-Z0-9]+$/`
1. Check if folder=ID
1. Check if ID is unique
1. Check JSON Schema
1. Check version

If one doesn't pass, the mod isn't shown in MJS+.

### Load order
The list of active mods and the order in which they load is in `active.json` file