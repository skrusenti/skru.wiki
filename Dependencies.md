## Development Dependencies
Contributing to Skru requires that you have some development dependencies installed:
- [git ^2.43](https://www.git-scm.com/downloads): version control.
- [Node.js 20.11.0 LTS](https://nodejs.org/en): JavaScript runtime. I recommend downloading via [nvm](https://nodejs.org/en).
    - [npm ^10.2.5](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm): JavaScript pkg manager. This is bundled with Node.js. 
- [Rust ^1.75](https://doc.rust-lang.org/book/ch01-01-installation.html): programming language. I recommend downloading via [rustup](https://rustup.rs/).
    - [cargo ^1.75](https://github.com/rust-lang/cargo): Rust pkg manager and build tool. This is bundled with Rust when downloaded via [rustup](https://rustup.rs/).
- [wasm-pack](https://github.com/rustwasm/wasm-pack): inject rust wasm pkg into js. Download with `cargo install wasm-pack`.