> **Człowiek wyruszył na spotkanie innych światów, innych cywilizacji, nie poznawszy do końca własnych zakamarków, ślepych dróg, studni, zabarykadowanych, ciemnych drzwi.**

## Setup
The setup can be set:

### RegisterPopups
> [!Warning]
> The method below does not work with Apple Sheets

Within the @main structure, call the `registerPopups()` method.<br>
It takes an optional argument, configBuilder, which can be used to configure some modifiers for all popups in the application.
``` swift
import MijickPopups

@main struct App_Main: App {
   var body: some Scene { WindowGroup {
       ContentView()
           .registerPopups { config in config
               .vertical { $0
                   .enableDragGesture(true)
                   .tapOutsideToDismissPopup(true)
                   .cornerRadius(32)
               }
               .centre { $0
                   .tapOutsideToDismissPopup(false)
                   .backgroundColor(.white)
               }
           }
   }}
}
```


### SceneDelegate
> [!Important]
> The method does work only with iOS