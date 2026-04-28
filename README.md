# usd_collection

Pre-converted USD assets mirroring [`urdf_collection`](https://github.com/bresilla/urdf_collection).

Each robot is a single flattened binary `.usdc` file at the same
relative path as its source URDF (the `urdf/` segment is dropped):

| URDF                                                     | USDC                                              |
|----------------------------------------------------------|---------------------------------------------------|
| `urdf_collection/matlab/husky_description/urdf/clearpathHusky.urdf` | `matlab/husky_description/clearpathHusky.usdc` |
| `urdf_collection/webots/robotti/urdf/robotti.urdf`       | `webots/robotti/robotti.usdc`                     |

Robots referencing texture maps carry a sidecar `Textures/`
directory next to their `.usdc`.

## Regenerate

```bash
# Per robot
u2u to-usd --flat --usdc <urdf_collection/.../foo.urdf> <usd_collection/.../>

# Whole collection (mirror layout)
# See urdf2usd's batch script.
```

## Excluded

`matlab/movo_description/movo.usdc` (182 MB) is over GitHub's 100 MB
single-file limit. Regenerate locally from
`urdf_collection/matlab/movo_description/urdf/kinovaMovo.urdf`.
