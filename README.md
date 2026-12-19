# Hello Tool Window

A sample [Intelicraft](https://github.com/InteliCraft/editor) plugin. It shows
the plugin API 0.2 at work:

- **Tools › Hello: Greet** shows a notification.
- A **Hello** tool window with a counter and an Increment button.
- A settings page under **Settings › Tools › Hello Tool Window**: the greeting,
  its ending, whether to shout it, and how much Increment adds.

## Building

```sh
rustup target add wasm32-wasip2
cargo build --release --target wasm32-wasip2
```

The component is `target/wasm32-wasip2/release/hello_toolwindow.wasm`.

## Releasing

Publishing a GitHub release tagged `v<version>` (the `version` in
`plugin.toml`) runs the [publish workflow](https://github.com/InteliCraft/plugins#publishing-a-plugin),
which builds the plugin, packs `hello-toolwindow-<version>.zip`, attests it
and attaches it to the release.

## Licence

MIT OR Apache-2.0.
