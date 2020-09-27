```swift
import UIKit
import RxSwift

final class MovieDetailViewController: UIViewController, DisposeContainer {
    let bag = DisposeBag()
    @IBOutlet private(set) var headerView: MovieDetailHeaderView!
    @IBOutlet private(set) var tipsView: MovieDetailTipsView!
    @IBOutlet private(set) var posterImageView: GradientImageView!
    @IBOutlet private(set) var backButton: UIButton!
}
```

And a simple protocol.
```swift
import RxSwift

protocol DisposeContainer {
    var bag: DisposeBag { get }
}
```
> There will be no code added inside this view controller, not even in extension, I promise😉

Interesting how? [Continue reading.](https://github.com/dmsl1805/Cookbook/wiki/Chapter-2.-Drive.)
