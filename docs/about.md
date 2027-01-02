# About

## License

SimuLancer is licensed under either of the
[Apache License 2.0](https://github.com/castle-suite/SimuLancer/blob/main/LICENSE-APACHE) or the
[MIT license](https://github.com/castle-suite/SimuLancer/blob/main/LICENSE-MIT), at your option.

The downloads and the Docker image come with the licenses of the software built into them, in
`THIRD-PARTY-LICENSES.txt`.

The [Python package](python/index.md) has the
[MIT license](https://github.com/castle-suite/SimuLancer/blob/main/python/LICENSE).

## Credits

SimuLancer is written in Rust. The command line uses [clap](https://github.com/clap-rs/clap),
the model files are read with [serde](https://serde.rs) and
[serde-saphyr](https://github.com/bourumir-wyngs/serde-saphyr), the web server runs on
[axum](https://github.com/tokio-rs/axum) and [Tokio](https://tokio.rs), and project
documentation is rendered with [pulldown-cmark](https://github.com/pulldown-cmark/pulldown-cmark).
The web pages use no third-party code and no web fonts. The wordmark is set in
[Montserrat](https://github.com/JulietaUla/Montserrat) (SIL OFL), outlined.

The Python package began in 2022 as
[siamese-optimizer](https://pypi.org/project/siamese-optimizer/), which simulated lines on SimPy.
Its ideas for designing a line went into SimuLancer itself, in the
[V-graph](methods/v-graph.md) and the search for the [best values](run/best-values.md).

## Contributing

SimuLancer is open source, and contributions are welcome.
[`CONTRIBUTING.md`](https://github.com/castle-suite/SimuLancer/blob/main/CONTRIBUTING.md) says how to
report a problem, suggest a feature or change the code.
