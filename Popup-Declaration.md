> Na wszystko, co się zdarzy, masz gotowy, przywieziony z Ziemi schemat. Jeżeli jakiś szczegół nie pasuje, to go po prostu odrzucasz.

## Popup Declaration
The framework provides the ability to present the popup in one of three predefined areas - `Top`, `Centre` or `Bottom`.<br>
The presentation area must be declared during the popup declaration, by conforming to one of the selected protocols:

- `TopPopup` - presents popup view from the top
- `CentrePopup` - presents popup view from the center
- `BottomPopup` - presents popup view from the bottom


### Example
To make the description a little clearer, let's do a mini-task where we create our first popup, which should be presented from the bottom of the screen of your device.

#### Declaring popup structure
``` swift
struct BottomCustomPopup: BottomPopup {
    var body: some View {
        Text("This is my first popup!")
    }
}
```
And yes, believe me or not, but that's all! We just defined a popup that can be presented from any place in your code. As simple as that.

#### Next steps
I suggest you to follow the tutorial by opening pages on which I show you how to:
- Present your popup
- Dismiss your popup
- Customize your popup