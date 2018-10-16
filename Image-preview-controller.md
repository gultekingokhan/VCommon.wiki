Follow the steps below to call image preview controller from your view controller.

## Usage
Initialize the image preview controller:

⚠️ Do not set nib name for it.
```swift 
let imagePreviewVC = V_ImagePreviewViewController()
```
Add `V_ImagePreviewDelegate` to your controller for using delegate methods of image preview controller. 

Set its delegate to your view controller:
```swift 
imagePreviewVC.delegate = self
```

Set the image that will shown on image preview controller:
```swift 
imagePreviewVC.imageToShow = UIImage(named: "spacex-example")
```

Finally, you can present the image preview controller like a normal view controller:
```swift 
present(imagePreviewVC, animated: true, completion: nil)
```

There is a delegate method for getting notified when the user taps close button on the left top corner (it is optional to use):
```swift
@objc optional func closeButtonTapped()
```

## Notes
You can also change the appearance of your image preview controller by editing attributes some of its UI elements such as:
* `imageView: UIImageView!`
* `closeButton: UIButton!`