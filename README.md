# rsmarkup

`rsmarkup` brings JSX-like markup to [GPUI](https://www.gpui.rs/), the UI framework behind Zed.
The `markup!` macro is a thin proc macro: it turns markup into the same GPUI builder chains you
would write by hand, so there is no runtime and no virtual DOM. For ready-made components, see
[rustcn](https://github.com/cultoftheai/rustcn), a port of [shadcn/ui](https://ui.shadcn.com/)
to GPUI that works well with `rsmarkup`.

## Workspace

| Path | Package | What it is |
|---|---|---|
| `crates/rsmarkup_macros` | `rsmarkup_macros` | The `markup!` proc macro (parser + codegen). Use `rsmarkup` instead. |
| `crates/rsmarkup` | `rsmarkup` | Re-exports `markup!` and provides `Fragment`. Depend on this one. |

## Syntax

| Markup | Expansion |
|---|---|
| `<Button>` / `<div>` | `Button::new()` / `div()` |
| `size={ButtonSize::Large}` | `.size(ButtonSize::Large)` |
| `label="Save"` | `.label("Save")` |
| `flex gap_2` | `.flex().gap_2()` |
| `{disabled}` | `.disabled(disabled)` |
| `on_mouse_down={MouseButton::Left, handler}` | `.on_mouse_down(MouseButton::Left, handler)` |
| `on:click={handler}` | `.on_click(handler)` |
| `footer=<Button>"Ok"</Button>` / `footer=<>..</>` | `.footer(Button::new().child("Ok"))` / `.footer(Fragment)` |
| `"text"` / `{expr}` / `{..iter}` | `.child("text")` / `.child(expr)` / `.children(iter)` |
| `if` / `if let` / `for` / `match` | conditional and repeated children |

Attributes are applied first, then children, both in source order. The macro does not know
any component: `rustc` checks every method, and errors point at your tokens.
See [docs/markup-syntax.md](docs/markup-syntax.md) for the full contract.

## Example

```rust
use gpui::{Context, IntoElement, Render, Window, div, prelude::*};
use rsmarkup::prelude::*;

struct Counter {
    count: usize,
}

impl Render for Counter {
    fn render(&mut self, _: &mut Window, _: &mut Context<Self>) -> impl IntoElement {
        markup! {
            <div flex flex_col gap_2>
                "Count: " {self.count.to_string()}
                if self.count > 10 {
                    <div text_color={gpui::red()}>"That is a lot"</div>
                }
            </div>
        }
    }
}
```

## Commands

```sh
cargo test --workspace
```

## Note on `runtime_shaders`

The workspace builds gpui with the `runtime_shaders` feature. On macOS, gpui then compiles
its Metal shaders when the app starts, so the build does not need the `metal` shader
compiler that only ships with the full Xcode. Command Line Tools are enough. Keep this
feature in the root `Cargo.toml`.
