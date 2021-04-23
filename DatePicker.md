```fsharp
DatePicker.datePicker [
    DatePicker.FirstDayOfWeek DatePicker.DayOfWeek.Monday
    DatePicker.Props [Style [Width 30]]
    DatePicker.ShowGoToToday false
    DatePicker.IsMonthPickerVisible false
    DatePicker.AllowTextInput true
    DatePicker.Value item.DateOfBirth
    DatePicker.ShowMonthPickerAsOverlay true
    DatePicker.IsRequired false
    DatePicker.OnSelectDate (fun dt -> dispatch SetBirthDate dt)
] []
```