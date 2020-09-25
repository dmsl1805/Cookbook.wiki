I use “drivers” to define and manipulate state. It can be a shared app component state or a simple view state. Equivalent to ViewModel in well known mvvm.

```swift
import RxSwift
import RxCocoa
import RxSwiftExt

protocol SearchDriving {
    var isSwitchHidden: Driver<Bool> { get }
    var isLoading: Driver<Bool> { get }
    var results: Driver<[SearchResultItem]> { get }
    var didSelect: Driver<SearchResultItem> { get }
    
    func search(_ query: String)
    func selectCategory(_ category: SearchResultItemType)
    func select(_ model: SearchResultItem)
}
```
```swift
final class SearchDriver: SearchDriving {
    // ...
}
```
[Next](https://github.com/dmsl1805/Cookbook/wiki/Chapter-3.-Binder.) I will show how to bind our ViewController with the Driver.