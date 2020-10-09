## State.
Let's begin with the `State`. It can be a shared app component state or a simple view state. 

I will not explain why state management is important to write better organised code. Here I will focus on how I usually use it. 

It is not possible to achieve perfect characteristics all of the [times](https://developer.apple.com/documentation/foundation/notificationcenter) due [to](https://developer.apple.com/documentation/coredata/nsmanagedobject) [legacy](https://developer.apple.com/documentation/swift/cocoa_design_patterns/using_key-value_observing_in_swift) Apple [patters](https://www.hackingwithswift.com/example-code/language/what-is-a-delegate-in-ios), but I hope that things will change over time [with](https://developer.apple.com/documentation/foundation/timer/timerpublisher) the [help](https://developer.apple.com/documentation/foundation/urlsession/processing_url_session_data_task_results_with_combine) of [`Combine`](https://developer.apple.com/documentation/foundation/notificationcenter/publisher). 

Rules for "perfect" `State`. :
* It is Observable. Every other component knows about `State` changes and can react immediately - perform actions or [side effects](https://www.pointfree.co/episodes/ep2-side-effects)
* It is immutable for the outside world. This means that other parts can only read it, observe and react, not to [change directly](https://www.pointfree.co/episodes/ep68-composable-state-management-reducers).

Here is simple possible definition of `State`
```swift
import RxSwift
import RxCocoa

protocol MovieDetailState {
    var data: Driver<MovieDetailData> { get }
    var close: Signal<Void> { get }
}
```
Where `data` is used to display some cells and `close` as navigation trigger.

## Action
`State` must be changed only through `Action`s. It is simply just has to pass information and trigger state change. 

Primitive action may be like this one:
```swift
protocol MovieDetailAction {
    func close()
}
```
## Driver. 
Driver holds `State` and mutates it in response to `Action`. The same as `ViewModel` in MVVM.

```swift
protocol MovieDetailDriving {
    var data: Driver<MovieDetailData> { get }
    var didClose: Driver<Void> { get }
    
    func close()
}
```
```swift
final class MovieDetailDriver: MovieDetailDriving {
    private let closeRelay = PublishRelay<Void>()
    
    private let id: Int
    private let api: TMDBApiProvider
    
    var data: Driver<MovieDetailData> {
        api.fetchMovieDetails(forMovieId: id)
            .unwrap()
            .compactMap(MovieDetailData.init)
            .asDriver()
    }
    
    var didClose: Driver<Void> { closeRelay.asDriver() }
    
    init(id: Int, api: TMDBApiProvider) {
        self.id = id
        self.api = api
    }
    
    func close() {
        closeRelay.accept(())
    }
}
```

[Next](https://github.com/dmsl1805/Cookbook/wiki/Chapter-3.-Binder.) I will show how to bind our ViewController with the Driver.