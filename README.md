# Qwen-drive

Qwen-drive project source code, original source archive, example data, and
model configuration. Model weights are excluded from this repository.

- [Project source and documentation](Qwen-Drive-1.0-main/README.md)
- Original source archive: `Qwen-Drive-1.0-main.zip`
- Model configuration and tokenizer files: `checkpoint/`
- [Checkpoint documentation](checkpoint/README.md)
- [Original license](Qwen-Drive-1.0-main/LICENSE)

## Download

```bash
git clone https://github.com/John122-art/Qwen-drive.git
```

This export contains all 188 original non-weight files. File sizes and
SHA-256 checksums are recorded in `UPLOAD_MANIFEST.json`.
The following weight files are intentionally omitted:

- `checkpoint/model.safetensors`
- `checkpoint/perception/model.safetensors`
- `checkpoint/planner-rl/model.safetensors`
