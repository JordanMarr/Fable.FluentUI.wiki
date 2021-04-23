## Command Bar Button Example
```fsharp
Stack.stack [Stack.Gap 6; Stack.Horizontal; Stack.Props [Style[Height "35px"]]] [

    Button.commandBarButton [
        Button.IconProps {| iconName = "Settings" |}
        Button.Title "Settings"
        Button.OnClick (fun e -> dispatch ShowSettingsPanel)
    ] [str "Settings"]

    Button.commandBarButton [
        Button.IconProps {| iconName = "Save" |}
        Button.OnClick (fun e -> dispatch Save)
    ] [str "Save"] 

    Button.commandBarButton [
        Button.IconProps {| iconName = "Cancel" |}
        Button.OnClick (fun e -> dispatch Cancel)
    ] [str "Cancel"] 
]
```

## Drop Down Command Bar Button List
```fsharp

// Select a row color theme
Button.commandBarButton [
    Button.IconProps {| iconName = "Color" |}
    Button.MenuProps (
        [ 
            Button.menuItem("theme0", "On Time", "Color", fun () -> dispatch (SelectTheme Themes.OnTime))
            Button.menuItem("theme1", "Delayed", "Color", fun () -> dispatch (SelectTheme Themes.Delayed))
            Button.menuItem("theme2", "Canceled", "Color", fun () -> dispatch (SelectTheme Themes.Canceled))
        ]
        |> Button.toMenuProps
    )
] [
    div [] [ strf "Theme: %s" (model.SelectedTheme.ToString()) ]
]
```