# Supplement to "Phase transitions in ternary Blackwell dominance"

This repository distributes the supplement to the article *Phase transitions in ternary Blackwell dominance* (2026). The supplement contains the certificate data and the programs that check the computer-assisted proofs.

## Download

The supplement is a single archive attached to release `v1.0`.

| File | Size | SHA-256 |
|---|---|---|
| `supplement.zip` | 611,717,388 bytes | `b1e665fcd6ca6d41656bd50887329fba978298333fb5cdcea5f97280ee6797c2` |

```sh
curl -LO https://github.com/FerdinandSchessl/ternary-blackwell-dominance-companion/releases/download/v1.0/supplement.zip
curl -LO https://raw.githubusercontent.com/FerdinandSchessl/ternary-blackwell-dominance-companion/main/SHA256SUMS
sha256sum -c SHA256SUMS
```

## Running the checks

After extraction, `supplement/README.md` maps each of the thirteen verification commands to the claim it checks. Twelve commands need CPython 3.12 and its standard library. The command `free` also compiles a C++17 program with GCC and OpenMP.

```sh
unzip supplement.zip
python3 -IBS supplement/verify.py nine
```

## License

MIT License, see `LICENSE`.
