> **Czas to iluzja - oznajmił. Tym bardziej czas lunchu.**

## Popup Customization

### Overview
Popups can be customized from two places: globally during [Setup](Setup) or individually, during [Popup Declaration](Popup-Declaration). If a method with the same name is called locally, then the global setting for that popup will be overridden.

### Globally

#### Overview

#### Code Example

#### Available Methods

- `popupHorizontalPadding(_ value: CGFloat) -> Self`
    - Sets the horizontal padding of the popup.
    - For `Top`, `Centre` and `Bottom` popups.
- `cornerRadius(_ value: CGFloat) -> Self`
    - a
    - For `Top`, `Centre` and `Bottom` popups.
- `backgroundColor(_ color: Color) -> Self`
    - a
    - For `Top`, `Centre` and `Bottom` popups.
- `overlayColor(_ color: Color) -> Self`
    - a
    - For `Top`, `Centre` and `Bottom` popups.
- `tapOutsideToDismissPopup(_ value: Bool) -> Self`
    - a
    - For `Top`, `Centre` and `Bottom` popups.

- `popupTopPadding(_ value: CGFloat) -> Self`
    - a
    - For `Top` and `Bottom` popups.
- `popupBottomPadding(_ value: CGFloat) -> Self`
    - a
    - For `Top` and `Bottom` popups.
- `dragThreshold(_ value: CGFloat) -> Self`
    - a
    - For `Top` and `Bottom` popups.
- `enableStacking(_ value: Bool) -> Self`
    - a
    - For `Top` and `Bottom` popups.
- `enableDragGesture(_ value: Bool) -> Self`
    - a
    - For `Top` and `Bottom` popups.


#### For `Top`, `Centre` and `Bottom` popups

#### For `Top` and `Bottom` popups

#### Usage


### Locally

#### Vertical & Centre

#### Only Vertical

#### Usage


### See also
- [Setup](Setup)
- [Popup Declaration](Popup-Declaration)
- [Popup Presentation](Popup-Presentation)
- [Popup Dismissal](Popup-Dismissal)