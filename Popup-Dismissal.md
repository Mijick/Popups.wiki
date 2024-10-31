> **Przez chwilę nic się nie działo. Potem - po jakiejś sekundzie - nadal nic się nie działo.**

## Popup Dismissal

### Overview
Dismissing a popup can be done in two ways - If you are working within the context of a `View`, simply call one of the functions described below. Otherwise (e.g., if you want to dismiss the popup from a `ViewModel`), prefix the method name with the `PopupManager` class. For the sake of clarity, we will use both ways in the code examples below.

### Available Methods
>[!Important]
> All the methods below take an optional argument, `popupManagerID`, which specifies the ID of the popup stack registered for a specific window (see [Setup](Setup) and [Popup Presentation](Popup-Presentation) pages for the reference). If more than one popup stack is registered, please ensure that you are dismissing the popup from the correct stack.

- ``func dismissLastPopup(popupManagerID: PopupManagerID = .shared)``
    - Dismisses the currently active popup.
- ``func dismissPopup(_ id: String, popupManagerID: PopupManagerID = .shared)``
    - Dismisses all popups with the specified identifier from the stack.
- ``func dismissPopup<P: Popup>(_ type: P.Type, popupManagerID: PopupManagerID = .shared)``
    - Dismisses all popups of the provided type from the stack.
- ``func dismissAllPopups(popupManagerID: PopupManagerID = .shared)``
    - Dismisses all popups from the stack.

### Code Examples
>[!Note] 
>In this section, we are using a popup structure declared [here](Popup-Declaration).

#### Dismissing the active popup
``` swift
// Inside a View
Button(action: { dismissLastPopup() }) {
    Text("Dismiss Popup")
}
```
``` swift
// Outside a View
PopupManager.dismissLastPopup()
```

#### Dismissing all the popups of a specified ID
``` swift
// Inside a View
Button(action: { dismissPopup("customPopupIdentifier") }) {
    Text("Dismiss Popup")
}
```
``` swift
// Outside a View
PopupManager.dismissPopup("customPopupIdentifier")
```

#### Dismissing all the popups of a specified type
``` swift
// Inside a View
Button(action: { dismissPopup(MyPopup.self) }) {
    Text("Dismiss Popup")
}
```
``` swift
// Outside a View
PopupManager.dismissPopup(MyPopup.self)
```

#### Dismissing all the popups
``` swift
// Inside a View
Button(action: { dismissAllPopups() {
    Text("Dismiss Popup")
}
```
``` swift
// Outside a View
PopupManager.dismissAllPopups()
```


### See also
- [Setup](Setup)
- [Popup Declaration](Popup-Declaration)
- [Popup Presentation](Popup-Presentation)
- [Popup Configuration](Popup-Configuration)