I use [“drivers”](https://github.com/ReactiveX/RxSwift/blob/main/Documentation/Traits.md#driver) to define and manipulate state. It can be a shared app component state or a simple view state. Equivalent to ViewModel in well known MVVM.

```swift
import RxSwift
import RxCocoa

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