```swift
import UIKit
import RxSwift

final class SearchViewController: UIViewController, DisposeContainer {
    let bag = DisposeBag()
    @IBOutlet private(set) var searchTextField: UITextField!
    @IBOutlet private(set) var segmentedControl: UISegmentedControl!
    @IBOutlet private(set) var tableView: UITableView!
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
