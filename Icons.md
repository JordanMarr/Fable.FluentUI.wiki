To use the icons, make sure to initialize them via your app entry point (usually Main.fs or App.fs):

```fsharp
Fable.FluentUI.Icons.initializeIcons()
```

```fsharp
Icons.icon [
    Icons.IconName "Link"
    Icons.Props [Props.Style [Color "green"; FontSize "18px"]]
] []
```