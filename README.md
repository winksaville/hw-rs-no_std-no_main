# hw-rs-no_std-no_main

Authored by Wink Saville and Claude 4.5

A hello world program written in Rust without the standard library and main function.
The `rust_eh_personality` function is required in dev builds otherwise `cargo build`
complains it's undefined. In actual fact it's never called but it's needed for
compilation to succeed in dev builds.

## Build Profiles

This project uses a custom `relver` profile instead of the built-in `release` profile.
Both `dev` and `relver` use identical optimization settings (`opt-level = 'z'`, LTO,
single codegen unit). The only difference is that `relver` strips symbols.

Why? Cargo doesn't allow `inherits` for built-in profiles like `release`, which would
require duplicating all settings. By using a custom `relver` profile that inherits
from `dev`, we have a single source of truth for optimization settings. This guarantees
that dev and relver produce identical machine code—relver is just stripped.

## Examples

### Dev build (with symbols for debugging)

```bash
$ cargo build
   Compiling hw-rs-no_std-no_main v0.1.0 (/home/user/hw-rs-no_std-no_main)
    Finished `dev` profile [optimized + debuginfo] target(s) in 0.25s

$ ./target/x86_64-unknown-linux-gnu/debug/hw-rs-no_std-no_main
Hello, world!

$ ls -l ./target/x86_64-unknown-linux-gnu/debug/hw-rs-no_std-no_main
-rwxr-xr-x 2 user user 11848 Jan  2 12:00 ./target/x86_64-unknown-linux-gnu/debug/hw-rs-no_std-no_main
```

### Relver build (stripped for distribution)

```bash
$ cargo build --profile relver
   Compiling hw-rs-no_std-no_main v0.1.0 (/home/user/hw-rs-no_std-no_main)
    Finished `relver` profile [optimized + debuginfo] target(s) in 0.25s

$ ./target/x86_64-unknown-linux-gnu/relver/hw-rs-no_std-no_main
Hello, world!

$ ls -l ./target/x86_64-unknown-linux-gnu/relver/hw-rs-no_std-no_main
-rwxr-xr-x 2 user user 1168 Jan  2 12:00 ./target/x86_64-unknown-linux-gnu/relver/hw-rs-no_std-no_main
```

The relver build is smaller (~1KB vs ~12KB) because symbols are stripped. The generated
machine code is identical, but if you compare relver binary against the stripped debug version
the results won't be byte for byte identical:
```bash
$ strip target/x86_64-unknown-linux-gnu/debug/hw-rs-no_std-no_main -o /tmp/dev-stripped
$ diff -s /tmp/dev-stripped target/x86_64-unknown-linux-gnu/relver/hw-rs-no_std-no_main
Binary files /tmp/dev-stripped and target/x86_64-unknown-linux-gnu/relver/hw-rs-no_std-no_main differ
```

The reason is the Rust's built-in `strip = true` and GNU `strip` produce
different ELF metadata ordering. But if you use GNU `strip` on the relver
and then diff the code the results are identical, proving the machine code
is identical:
```bash
$ strip target/x86_64-unknown-linux-gnu/relver/hw-rs-no_std-no_main -o /tmp/relver-stripped
$ diff -s /tmp/dev-stripped /tmp/relver-stripped
Files /tmp/dev-stripped and /tmp/relver-stripped are identical
```

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or http://apache.org/licenses/LICENSE-2.0)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or http://opensource.org/licenses/MIT)

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall
be dual licensed as above, without any additional terms or conditions.
