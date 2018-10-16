Follow the steps below to use the picker view in your view controller.

## Usage
Initialize the picker view:
```swift 
var pickerView = V_PickerView()
```

Add `V_PickerViewDelegate` to your controller for using delegate methods of picker view.

Set its delegate to view controller:
```swift 
pickerView?.delegate = self
```

Load the data from array of type `[String]`:
```swift 
pickerView?.data = ["1", "2", "3"]
```

Finally, you can present the picker view with `show()` method:
```swift 
pickerView?.show(from: self)
```

There is a delegate method for getting notified when the user picks an item from the picker view:
```swift
func didSelectIndexFromPickerView(index: Int) {
    print("Selected index from picker: \(index)")
}
```

## Notes
You can also change the appearance of your picker view by editing attributes some of its UI elements such as:
* `closeButton: UIButton!`
* `titleLabel: UILabel!`
* `chooseButton: UIButton!`
