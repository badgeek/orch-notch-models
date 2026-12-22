# orch-notch-models

Model files for OrchNotch's karaoke "minus one" (removing the singer's voice).
The app downloads them by itself; the file is in the [releases](../../releases).

## htdemucs_split_coreml.onnx (v1)

Hybrid Transformer Demucs (`htdemucs`) by Meta / Facebook Research, exported to
ONNX and arranged so that CoreML can run it on Apple Silicon. The weights are
unchanged; only the format differs.

- Size: 171,852,330 bytes
- SHA-256: `845c622f86c307641e5e9e7b3e112dad2dea46897b57a6ac9e4862333fef1f76`

## Credits and licences

- Model and weights: [facebookresearch/demucs](https://github.com/facebookresearch/demucs), MIT, see `LICENSE-demucs`.
- The export script is based on the one in charon, MIT, see `LICENSE-charon`.
