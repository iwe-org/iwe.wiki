Installation instructions are below. Editor integration is covered in the [quick start](https://iwe.md/quick-start) section.

### From The AUR

Arch Linux users can install the `iwe-bin` or `iwe-git` packages. They include the `iwe` and `iwes` binaries.

```bash
# You can use your favorite AUR helper.
paru -S iwe-bin
paru -S iwe-git
```

> The AUR packages are maintained by [ficcdaf](https://github.com/ficcdaf), and not the owner of this repository. If you're having issues with them, please refrain from leaving issues upstream; instead, leave a comment on the AUR or contact the linked [AUR maintainer email](https://aur.archlinux.org/account/ficcdaf). 

### From Crates.IO

- Rust and Cargo must be installed on your system. You can get them from [rustup.rs](https://rustup.rs).

IWE is available at [crates.io](https://crates.io/crates/iwe). You can install IWE using cargo (and [iwes](https://crates.io/crates/iwes) for LSP server)

```sh
cargo install iwe
cargo install iwes
```

The binaries will be installed to `$HOME/.cargo/bin`. You may need to add it to your `$PATH`.

### From Source

Clone the repository, navigate into the project directory, and build the project:

```sh
git clone git@github.com:iwe-org/iwe.git
cd iwe
cargo build --release
```

This will create executables located in the `target/release` directory.
