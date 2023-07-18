<div align = 'center'>

![SwiftUI Style Guide](https://github.com/dnd-side-project/dnd-9th-2-ios/assets/71776532/8914ccf5-ee19-4c74-ba9f-14969610d554)

</div>

# View

## 변수 & 상수 순서

View 내부의 변수 순서는 다음 순서대로 작성한다.

1. typealias
2. View 내에서 사용할 상수들
3. 프로퍼티 래퍼(`@`)가 붙은 객체 `(@ObservedObject`, `@StateObject`)
4. 일반 변수 & 상수
5. 프로퍼티 래퍼(`@`)가 붙은 변수 상수 ( `@State`, `@Binding` 등)
6. body: some View
7. body안에서 사용하는 View 들

```swift
struct TruckOrdersCard: View {

  typealias ViewController = UIViewController

  private struct Constant {
    static var distance:Double = 1000 
  }
  // 혹은 var distance: Double = 1000

  @ObservedObject var model: FoodTruckModel
    
  var orders: [Order] { model.orders }
  var navigation: TruckCardHeaderNavigation = .navigationLink
    
  @State private var pulseOrderText = false
  //...


  var body: some View {
  //...
  list
  }

  var list: some View {
  //...
  orderRows()
  }

  func orderRows(_ orders: [Order]) -> some View {
  //...
  }
}
```

## 후위 메소드, 클로저

SwiftUI View 뒤에 오는 메소드 & 클로저는 다음 순서대로 작성한다.

1. Style (frame, padding 등)
2. 상위 View Style (Navigation, TabBar, toolbar 설정 등)
3. Action (onChange, onAppear 등)
4. task

```swift
VStack {
	//
}
  .frame(maxWidth: .infinity, maxHeight: .infinity)
  .background()
  .navigationTitle(city.name)
  .onAppear { }
  .task { }
```

# 레퍼런스

Apple 예시 프로젝트를 기반으로 작성했습니다.
- https://developer.apple.com/documentation/swiftui/food_truck_building_a_swiftui_multiplatform_app
- https://developer.apple.com/documentation/swiftui/fruta_building_a_feature-rich_app_with_swiftui