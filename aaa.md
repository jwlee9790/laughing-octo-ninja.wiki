### Swift 싱글톤 ([링크][swift_singletone])
####클래스 상수 (static let)

```swift
class SingletonA {

  static let sharedInstance = SingletonA()
    
  init() {
    println("AAA");
  }
  
}
```
#### Nested struct

```swift
class SingletonB {

    class var sharedInstance: SingletonB {
        struct Static {
            static let instance: SingletonB = SingletonB()
        }
        return Static.instance
    }

}
```
#### dispatch_once
```swift
class SingletonC {

    class var sharedInstance: SingletonC {
        struct Static {
            static var onceToken: dispatch_once_t = 0
            static var instance: SingletonC? = nil
        }
        dispatch_once(&Static.onceToken) {
            Static.instance = SingletonC()
        }
        return Static.instance!
    }
}
```


### View Controller 간 Communications







- AppDelegate 접근  
 - AppDelegate.sharedDelegate 클래스 메소드 정의


- DataSource 를 ViewController와 분리 (코드 재사용을 위해)
 - [관련링크][lighter_view_controller]
 - 새로운 클래스? DataSource는 MVC 중 모델에 가깝다?
 - 모델클래스를 만들고, 그것의 extension으로 
 - 모델클래스를 만들고, 그것의 extension으로 테이블뷰에 데이터를 
 제공하는 메소드를 만드는 것은 어떨까?
 - DataSource의 일반화(Array를 주로 쓴다, Array를 다루는
   모든 테이블 뷰의 DataSource 클래스
 - extension?
 - Model을 다루는 뷰컨트롤러의 logic 코드를 Model의 카테고리로 옮김
 - 개별 Model 코드로 옮기기 어려우면 그 모델의 집합을 다루는 Store 클래스로 옮긴다.




 ### 현재 코드 이슈
 - view controller가 해당 컨트롤러 내에 있는 view들의 data source를 도맡고 있다. 
 - controller가 
 - sdaf


 
[lighter_view_controller]: http://www.objc.io/issues/1-view-controllers/lighter-view-controllers/ "objc.io - Lighter View Controllers"

[swift_singletone]: https://github.com/hpique/SwiftSingleton "Github - hpique - SwiftSingleton"

 