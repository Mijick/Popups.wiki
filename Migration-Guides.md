> **Życie jest jakąś formą trwania obleczonej w ciała informacji.**

## Migration Guides

### 2.x.x -> 3.0.0
- **Package Name**: We changed the library name from `MijickPopupView` to `MijickPopups`
- **Setup**: Method `implementPopupView()` has been renamed to `registerPopups()`
- **Popup**: `createContent() -> some View` method has been deleted. Please declare the popup content with `body: some View` instead
- **Popup Declaration**: The parameter of the method `configurePopup()` has been renamed from `popup` to `config`
- **Popup Declaration**: Methods `onDismiss()` and `onFocus()` has been moved directly to the `Popup` structure
- **Popup Presentation**: The `showAndStack()` method was renamed to `present()`. The method `showAndReplace()` has been removed
- **Popup Dismissal**: Method `dismiss()` was renamed to `dismissLastPopup()`
- **Popup Customization**: Minor changes have been made to the naming


### 3.x.x -> 4.0.0
...