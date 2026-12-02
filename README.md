# Advent of Soroban

## Una sola vez

Workspace en la raíz (`Cargo.toml`):

```toml
[workspace]
resolver = "2"
members = ["rust/*"]
```

## Cada día

```bash
cargo new --lib rust/dia-XX      # 1. crear carpeta del día
# 2. escribir la solución en rust/dia-XX/src/lib.rs
cargo test -p dia-XX             # 3. probar (repetir las veces que haga falta)
git add -A && git commit -m "dia XX" && git push   # 4. guardar
```

- `cargo test` (sin `-p`) desde la raíz: corre todos los días.
