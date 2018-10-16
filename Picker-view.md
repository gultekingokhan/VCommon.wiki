Follow the steps below to use the picker view in your view controller.

Initialize the picker view:
```swift 
var pickerView = V_PickerView()
```

Add `V_PickerViewDelegate` to your controller for using delegate methods of picker view

Set its delegate to view controller:
```swift 
pickerView?.delegate = self
```

Load the data:
```swift 
pickerView?.data = ["1", "2", "3"]
```

Finally, you can present the picker view with `show()` method:
```swift 
pickerView?.show(from: self)
```