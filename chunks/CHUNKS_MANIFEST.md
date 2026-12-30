# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，17628 字节，SHA-256 `263509dff69967bb87cdc89b1b3bd47db1fd7e00291b776988e173a55bd2bf77`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 23504 个字符的 base64 串；`base64.b64decode(...)` 后应为 17628 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `6c2cabe1e31ab729d2e754150442228053b3a6ce470edde80f0393066378d15a` | 6000 | `6f14d04f3ffabb2c43a5db1a2f1340855aca72510209c5520234b08fc9d45798` |
| `part02.txt` | 8000 | `5a0e9d40f8c7acbccfab13aa3941f427530c454cc71acca5e4f1f9456cf17d6f` | 6000 | `80cd8fb8f2beb22dba3c877fb6687e8245c271646d71a1003c1b863de9ffe1d0` |
| `part03.txt` | 7504 | `f4f8ff97413318ef70eecedc520f9903acffc87a300443f3da65f10158baea1f` | 5628 | `15642778c314b56251c016bed1001e5dea6241327c76527919a50338b4a95480` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "6c2cabe1e31ab729d2e754150442228053b3a6ce470edde80f0393066378d15a", "decoded_bytes": 6000, "decoded_sha256": "6f14d04f3ffabb2c43a5db1a2f1340855aca72510209c5520234b08fc9d45798"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "5a0e9d40f8c7acbccfab13aa3941f427530c454cc71acca5e4f1f9456cf17d6f", "decoded_bytes": 6000, "decoded_sha256": "80cd8fb8f2beb22dba3c877fb6687e8245c271646d71a1003c1b863de9ffe1d0"}, {"part": "part03.txt", "chars": 7504, "text_sha256": "f4f8ff97413318ef70eecedc520f9903acffc87a300443f3da65f10158baea1f", "decoded_bytes": 5628, "decoded_sha256": "15642778c314b56251c016bed1001e5dea6241327c76527919a50338b4a95480"}]
```

