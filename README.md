# Blood UI Gallery

A desktop gallery of the ready-made components in `ui.kit`, the UI kit of the
[Blood](https://github.com/anomalyco/blood) language. Every component is live, and each one shows
the name of the function that draws it.

![Inputs page](docs/inputs-dark.png)

## Run it

You need Blood 0.0.19 and Clang 16 or later. The gallery was tested on macOS arm64 only.

```sh
blood build gallery.main -o gallery
./gallery
```

## Pages

| Page | Components |
|---|---|
| [Buttons](docs/buttons-dark.png) | button, icon button |
| [Inputs](docs/inputs-dark.png) | text field, switch, checkbox, radio group, slider, segments, select |
| [Navigation](docs/navigation-dark.png) | tabs, accordion |
| [Surfaces](docs/surfaces-dark.png) | card, badge, keyboard key, avatar, divider |
| [Feedback](docs/feedback-dark.png) | callout, toast, progress bar, meter, spinner, rolling number, skeleton, empty state |
| [Overlays](docs/overlays-dark.png) | dialog, drawer, popover, tooltip, menu |

The switch in the sidebar changes between the dark and the light theme.
The [`docs`](docs) folder has images of both.

## Add a component

1. Add an `example(..)` block to the correct page in `pages.blood`.
2. If the component has state, add a field to `Model` and a message to `Msg` in `model.blood`.
3. Run `blood test`.
4. Run `./gallery --shots docs` to render the images again.

## License

[MIT](LICENSE)
