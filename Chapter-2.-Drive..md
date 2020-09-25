I use [“drivers”](https://github.com/ReactiveX/RxSwift/blob/main/Documentation/Traits.md#driver) to define and manipulate state. It can be a shared app component state or a simple view state. Equivalent to ViewModel in well known MVVM.

```swift
import RxSwift
import RxCocoa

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
Full implementation can be found [here.](https://github.com/dmsl1805/ios-architecture/blob/dsml/tmdb-rx-driver/tmdb-rx-driver/Scenes/Search/SearchDriver.swift)

[Next](https://github.com/dmsl1805/Cookbook/wiki/Chapter-3.-Binder.) I will show how to bind our ViewController with the Driver.