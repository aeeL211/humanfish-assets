# humanfish-assets

Binary engine weights for the `chessHack` launcher. This repository holds no
source code.

The launcher downloads both files once, verifies the SHA-256 and keeps them in
its private app storage; nothing here is executed.

| File | Bytes | SHA-256 |
| --- | --- | --- |
| `maia3-23m.m3w` | 45,346,878 | `9d9613bef8183a3e10c6a84174501e9a9d9e8e4e9e93a54d0c1d0e40151d0ebe` |
| `nn-1a298aa575a0.nnue` | 98,511,183 | `1a298aa575a085434d29027978dc36867fe9c5bcea9376654b7a8eba1e52dfc2` |

## Sources and licences

- `maia3-23m.m3w` is Maia3 23M, converted from the released ONNX export to the
  `.m3w` container by `tools/humanfish/tools/export_maia3_onnx.py` in the
  launcher repository. Maia is released by CSSLab (University of Toronto)
  under the MIT licence.
- `nn-1a298aa575a0.nnue` is the Stockfish 19 evaluation net, redistributed
  unchanged from `https://data.stockfishchess.org/nn/`. Stockfish is GPLv3.
