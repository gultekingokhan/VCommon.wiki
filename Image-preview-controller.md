        let imagePreviewVC = V_ImagePreviewViewController()
        imagePreviewVC.imageToShow = UIImage(named: "spacex-example")
        imagePreviewVC.delegate = self
        present(imagePreviewVC, animated: true, completion: nil)