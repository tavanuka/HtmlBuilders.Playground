# HtmlBuilders Playground

A sandbox project for the DEVWARE **Weiterbildung**. The goal is to give you
some hands-on practice with `CssBuilder` and `StyleBuilder` before they show up
in our production codebase. Fork the repo, build a small Blazor component or
two, and play around until the API feels natural.

## What this repo contains

```
HtmlBuilders.Playground.slnx       solution
├── HtmlBuilders.Shared/           the builders you'll be exercising
│   ├── CssBuilder.cs
│   ├── StyleBuilder.cs
│   ├── ValueBuilder.cs
│   └── StringBuilderCache.cs
└── HtmlBuilders.Playground/       Blazor WebAssembly app — your sandbox
    ├── Pages/
    └── Layout/
```

`HtmlBuilders.Shared` is a thin .NET 10 class library. `HtmlBuilders.Playground`
is the Blazor WebAssembly host where you'll wire up components that use the
builders.

## Getting started

1. **Fork** this repository to your own account.
2. Clone your fork and open `HtmlBuilders.Playground.slnx` in Rider or
   Visual Studio (or just `dotnet run` from the playground folder).
3. Run it:
   ```bash
   dotnet run --project HtmlBuilders.Playground
   ```

## Why these builders exist

When a component's `class` or `style` attribute depends on parameters,
state, or splatted attributes, the obvious approaches all have downsides:

- **String interpolation** — easy to write, hard to read once two or three
  conditions stack up. Trailing spaces and double spaces are common.
- **`string.Join` over a list** — better, but you still build a temporary list
  on every render, and conditional values turn into `condition ? "x" : null`
  expressions that get noisy fast.
- **A manual `StringBuilder`** — performant, but verbose, and every component
  reinvents the same helpers.

`CssBuilder` and `StyleBuilder` are small, fluent wrappers around a pooled
`StringBuilder` that solve exactly these problems. They:

- read top-to-bottom like a recipe,
- handle the separator (space for classes, semicolon for styles) for you,
- accept conditions inline (`bool`, `bool?`, `Func<bool>`),
- accept value factories (`Func<string?>`) so the value is only computed when
  the condition is true,
- and integrate with splatted `additionalAttributes` so consumer-supplied
  `class` / `style` survive your component's own additions.

## CssBuilder — quick tour

```csharp
using HtmlBuilders.Shared;

var classes = CssBuilder.Default("btn")
    .AddClass("btn-primary",  Variant == ButtonVariant.Primary)
    .AddClass("btn-secondary", Variant == ButtonVariant.Secondary)
    .AddClass("btn-lg",        Size == ButtonSize.Large)
    .AddClass("is-loading",    IsLoading)
    .AddClass("is-disabled",   () => IsDisabled || IsLoading)
    .AddClassFromAttributes(AdditionalAttributes)
    .Build();
// → "btn btn-primary btn-lg is-loading is-disabled custom-from-caller"
```

In a Razor component:

```razor
@* Button.razor *@
<button class="@ClassNames" @attributes="AdditionalAttributes" disabled="@IsDisabled">
    @ChildContent
</button>

@code {
    [Parameter] public ButtonVariant Variant { get; set; } = ButtonVariant.Primary;
    [Parameter] public ButtonSize Size { get; set; } = ButtonSize.Medium;
    [Parameter] public bool IsLoading { get; set; }
    [Parameter] public bool IsDisabled { get; set; }
    [Parameter] public RenderFragment? ChildContent { get; set; }

    [Parameter(CaptureUnmatchedValues = true)]
    public IReadOnlyDictionary<string, object>? AdditionalAttributes { get; set; }

    private string ClassNames => CssBuilder.Default("btn")
        .AddClass($"btn-{Variant.ToString().ToLowerInvariant()}")
        .AddClass("btn-lg",       Size == ButtonSize.Large)
        .AddClass("btn-sm",       Size == ButtonSize.Small)
        .AddClass("is-loading",   IsLoading)
        .AddClass("is-disabled",  IsDisabled)
        .AddClassFromAttributes(AdditionalAttributes)
        .Build();
}
```

Notice how `AddClassFromAttributes` lets the caller pass `class="my-custom"`
without you having to merge strings by hand.

## StyleBuilder — quick tour

```csharp
var style = StyleBuilder.Empty()
    .AddStyle("color",        "red",          IsError)
    .AddStyle("color",        "green",        IsSuccess)
    .AddStyle("width",        $"{Width}px",   Width.HasValue)
    .AddStyle("display",      "none",         () => !IsVisible)
    .AddStyleFromAttributes(AdditionalAttributes)
    .Build();
// → "color:red;width:120px;"
```

For properties with multiple space-separated values (e.g. `border`,
`transform`, `box-shadow`), use the `ValueBuilder` overload:

```csharp
var style = StyleBuilder.Empty()
    .AddStyle("border", v => v
        .AddValue("1px")
        .AddValue("solid")
        .AddValue("red",  IsError)
        .AddValue("gray", !IsError))
    .Build();
// → "border:1px solid red;"
```

## Letting callers extend your component

Every reusable component should let its callers extend the styling — otherwise
they'll fork your component the first time the design needs to drift. The
builders give you two reasonable patterns; pick whichever fits, but pick one.

**1. Splat + merge.** Capture unmatched attributes and feed them into
`AddClassFromAttributes` / `AddStyleFromAttributes`. The caller writes
`<MyButton class="ml-2" style="margin-top:4px" />` and both end up appended to
whatever your component produced.

```csharp
[Parameter(CaptureUnmatchedValues = true)]
public IReadOnlyDictionary<string, object>? AdditionalAttributes { get; set; }

private string ClassNames => CssBuilder.Default("btn")
    .AddClass("btn-primary", Variant == ButtonVariant.Primary)
    .AddClassFromAttributes(AdditionalAttributes)
    .Build();
```

Don't forget to actually splat the rest of the attributes too:
`<button class="@ClassNames" @attributes="AdditionalAttributes">`.

**2. A dedicated `Class` / `Style` parameter.** If you want a named,
discoverable knob, take the values directly. This is what design-system
libraries usually do, because it documents the parameter and lets you write
strongly-typed wrappers.

```csharp
[Parameter] public string? Class { get; set; }
[Parameter] public string? Style { get; set; }

private string ClassNames => CssBuilder.Default("btn")
    .AddClass("btn-primary", Variant == ButtonVariant.Primary)
    .AddClass(Class)
    .Build();
```

Either way, the rule is the same: **caller input always survives**.
Components that silently swallow caller classes are the reason design
systems get abandoned and rewritten.

## Suggested exercises

Pick **one or two** of these and put the result in a new page under
`HtmlBuilders.Playground/Pages/`. Just get the feel for it when they are good and when they arent.

### 1. `Alert` component

A Bootstrap-style alert that takes a `Severity` parameter
(`Info`, `Success`, `Warning`, `Danger`), an optional `Dismissible` flag, and
forwards a caller-supplied `class`.

- Classes to produce: `alert alert-info`, `alert alert-success alert-dismissible`, …
- Bonus: add an inline `style` that sets `border-left-width` based on severity.

### 2. `Badge` component

A small pill that takes `Color` (string), `Outline` (bool), and `Pill` (bool).

- Outlined badges should use a different class set than filled ones.
- Use `StyleBuilder` to set `background-color` when `Color` is a custom hex
  value instead of a Bootstrap variant.

### 3. `Card` component

A card with a header, body, and optional footer slot.

- Use `CssBuilder` to toggle `card-borderless`, `shadow-sm`, `shadow-lg`.
- Use `StyleBuilder` with the `ValueBuilder` overload to compose a
  `box-shadow` from multiple conditional values.

### 4. `ProgressBar` component

A progress bar with `Value` (0–100), `Variant`, `Striped`, and `Animated`.

- Classes change with variant and animation flags.
- Inline `width: {Value}%` belongs in a `StyleBuilder`, not in interpolation —
  notice how much nicer it reads with caller styles merged in.

### 5. Free-form

Build any small component from a design system you know (Tailwind, Bootstrap,
MUI, etc.). The only rule: every `class` and `style` attribute on a rendered
element must go through `CssBuilder` / `StyleBuilder`.

## What to look out for

- **`Build()` is consuming.** It releases the pooled `StringBuilder` back to
  the cache, so calling `Build()` twice on the same builder is a bug — wire
  it into the `class`/`style` attribute exactly once per render.
- **Builders are `readonly struct`s** that wrap a pooled `StringBuilder`.
  Don't store one in a field across renders; build it in a method or
  computed property that runs each render.
- Prefer the **conditional overloads** (`AddClass("x", when)`) over wrapping
  the call site in an `if`. That's most of the readability win.
- Use `AddClassFromAttributes` / `AddStyleFromAttributes` whenever your
  component splats `AdditionalAttributes` — otherwise caller-supplied
  `class="…"` will silently replace yours.

## Where should I actually build the string?

The default — an expression-bodied property — is almost always the right
choice:

```csharp
private string ClassNames => CssBuilder.Default("btn")
    .AddClass("btn-primary", Variant == ButtonVariant.Primary)
    .AddClassFromAttributes(AdditionalAttributes)
    .Build();
```

Blazor only evaluates it during render, the `StringBuilder` is pooled, and
you can't accidentally serve a stale value if parameters change.

**`OnParametersSet` becomes worth it when both of these are true:**

1. The component re-renders often for reasons *other than* parameter
   changes (animations, frequent local input events, cascading values),
   **and**
2. The class/style string depends only on parameters — not on any internal
   state that changes between parameter pushes.

Then you compute once per parameter push and cache the result in a field, so
the unrelated re-renders skip the work entirely:

```csharp
private string _classNames = "";

protected override void OnParametersSet()
{
    _classNames = CssBuilder.Default("btn")
        .AddClass($"btn-{Variant.ToString().ToLowerInvariant()}")
        .AddClass("btn-lg", Size == ButtonSize.Large)
        .AddClassFromAttributes(AdditionalAttributes)
        .Build();
}
```

One trap to avoid: **cache the string, never the `CssBuilder`**. The builder
holds a `StringBuilder` borrowed from the shared pool; `Build()` returns it.
A `CssBuilder` stored in a field would keep that pooled instance alive (or
worse, hand it to someone else after `Build()` released it). Hold the
`string` result, not the builder.

If you find yourself reaching for `OnParametersSet` on a simple component
just for performance, don't — measure first. The pooled builder is already
cheap on every render.

## Submitting your work

Let me know if you have any questions or when you are done. I am curious how it will look like and your thoughts on it.
You can also open a PR with your changes to this so we can have a look at it together.

Happy building.