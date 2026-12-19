# flutter-engine-arm64-builder

GitHub Actions workflow to cross-compile `libflutter_engine.so` (Embedder API), `flutter_embedder.h`, `icudtl.dat`, and `gen_snapshot` for `linux-arm64` from the Flutter monorepo (`flutter/flutter`).

Trigger via **Actions -> Build Flutter Engine (linux-arm64) -> Run workflow** or:

```bash
gh workflow run build.yml -f flutter_ref=master -f runtime_mode=release
```
