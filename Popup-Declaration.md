> Na wszystko, co się zdarzy, masz gotowy, przywieziony z Ziemi schemat. Jeżeli jakiś szczegół nie pasuje, to go po prostu odrzucasz.

## Popup Declaration

### Prerequisites
The framework provides the ability to present a view as a popup in one of three predefined areas - `Top`, `Centre` or `Bottom`.<br>
The presentation area must be chosen during the popup declaration, by conforming to one of the selected protocols:

- `TopPopup` - presents popup view from the top
- `CentrePopup` - presents popup view from the center
- `BottomPopup` - presents popup view from the bottom

### Functions in Custom Popup Declaration
The protocol Popup and its extensions define several functions:
- var body: some View
   - Defines a view to act as a popup 
- func configurePopup(config: Config) -> Config
   - Configures the popup. If not called, the popup inherits the configuration from GlobalConfigContainer.
- func onFocus()
   - Triggered every time a popup is at the top of the stack.
- func onDismiss()
   - Triggered when a popup is dismissed.