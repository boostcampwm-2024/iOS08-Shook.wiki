## 목차

- [Version 1.1](#version-1-1)
    - [업데이트](#업데이트)
    - [고려사항](#업데이트)
- [Version 1.0](#version-1-0)
    - [뷰 라이프 사이클 프로토콜](#뷰-라이프-사이클-프로토콜)
    - [실제 사용하는 부모클래스](#실제-사용하는-부모클래스)
    - [사용 예시](#사용-예시)
- [추가 자료](#추가-자료)

## Version 1.1

### 업데이트 

- `ViewModel`이 추가되었습니다.
- `BaseViewController`에 `ViewModel`을 입력받고 `setupBind`를 호출합니다.

```swift
public protocol ViewModel {
    associatedtype Input
    associatedtype Output
    
    func transform(input: Input) -> Output
}

open class BaseViewController<VM: ViewModel>: UIViewController, ViewLifeCycle {
    public var viewModel: VM
    
    public init(viewModel: VM) {
        self.viewModel = viewModel
        super.init(nibName: nil, bundle: nil)
    }
    
    required public init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    open override func viewDidLoad() {
        super.viewDidLoad()
        setupViews()
        setupStyles()
        setupLayouts()
        setupActions()
        setupBind()
    }
    
    open func setupBind() { }
    //... 생략
}
```

- `Cell`에 `Identifier` 계산속성이 추가되었습니다.

```swift
open class BaseCollectionViewCell: UICollectionViewCell, ViewLifeCycle {
    public static var identifier: String {
        String(describing: Self.self)
    }

    //... 생략
}
```

- `BaseViewController`에서 `setupStyles`위치가 `viewDidLayoutSubviews`에서 호출되지 않고, `viewDidLoad`에서 호출됩니다.

```swift
open class BaseViewController<VM: ViewModel>: UIViewController, ViewLifeCycle {
    //... 초기화 생략
    
    open override func viewDidLoad() {
        super.viewDidLoad()
        setupViews()
        setupStyles()
        setupLayouts()
        setupActions()
        setupBind()
    }

    //... 이하 생략
}
```

### 고려사항
- `setupStyles`의 정확한 정의 및 호출 시점 재정의가 필요합니다.
- `ViewModel`과 엮이면서 `BaseViewController`의 제약사항이 추가되었습니다.

## Version 1.0

### 뷰 라이프 사이클 프로토콜

- 아래의 6가지 경우로 뷰를 관리합니다.

```swift
public protocol ViewLifeCycle {
    /// 뷰를 초기화하는 메서드입니다.
    /// 이 메서드에서 뷰를 생성하고 기본 설정을 추가하세요.
    func setupViews()

    /// 레이아웃을 초기화하는 메서드입니다.
    /// 이 메서드에서 제약 조건을 정의하거나 뷰의 위치를 설정하세요.
    func setupLayouts()

    /// 레이아웃을 업데이트하는 메서드입니다.
    /// 레이아웃 요구사항이 변경되었을 때 이 메서드를 호출하여 변경 사항을 반영하세요.
    func updateLayouts()

    /// 스타일을 초기화하는 메서드입니다.
    /// 이 메서드에서 폰트, 색상, 테마 등 스타일과 관련된 속성을 설정하세요.
    func setupStyles()

    /// 스타일을 업데이트하는 메서드입니다.
    /// 테마나 외관 설정이 변경되었을 때 이 메서드를 호출하여 변경 사항을 반영하세요.
    func updateStyles()
    
    /// 액션을 초기화하는 메서드입니다.
    /// 이 메서드에서 버튼 클릭 이벤트, 제스처, 사용자 상호작용에 대한 동작을 설정하세요.
    func setupActions()
}
```

### 실제 사용하는 부모클래스

- 아래와 같이 만들어진 `BaseViewController`를 만들어 각 함수를 `override`하여 사용하면 됩니다.

```swift
open class BaseViewController: UIViewController, ViewLifeCycle {
    open override func viewDidLoad() {
        super.viewDidLoad()
        setupViews()
        setupLayouts()
        setupActions()
    }

    open override func viewDidLayoutSubviews() {
        super.viewDidLayoutSubviews()
        setupStyles()
    }
    
    // MARK: - View Life Cycle    
    open func setupViews() { }
    
    open func setupStyles() { }
    
    open func updateStyles() { }
    
    open func setupLayouts() { }
    
    open func updateLayouts() { }
    
    open func setupActions() { }
}
```

- 이 외에도 `BaseCollectionViewCell`, `BaseTableViewCell`, `BaseView`를 상속받아 사용할 수 있습니다.

### 사용 예시

- 간단한 Table뷰 예시

```swift
final class SampleViewController: ViewController {
    private let tableView = UITableView()
    private let data = ["Row 1", "Row 2", "Row 3", "Row 4", "Row 5"]
    
    override func setupViews() {
        super.setupViews()
        tableView.register(SampleTableViewCell.self, forCellReuseIdentifier: SampleTableViewCell.identifier)
        tableView.dataSource = self // 생략하였습니다.
        tableView.delegate = self // 생략하였습니다.
        view.addSubview(tableView)
    }
    
    override func setupLayouts() {
        super.setupLayouts()
        tableView.translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            tableView.topAnchor.constraint(equalTo: view.topAnchor),
            tableView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
            tableView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
            tableView.bottomAnchor.constraint(equalTo: view.bottomAnchor)
        ])
    }
}

final class SampleTableViewCell: TableViewCell {
    static let identifier = "SampleTableViewCell"
    
    private let titleLabel = UILabel()
    
    override func setupViews() {
        super.setupViews()
        titleLabel.textAlignment = .left
        titleLabel.font = UIFont.systemFont(ofSize: 16)
        contentView.addSubview(titleLabel)
    }
    
    override func setupLayouts() {
        super.setupLayouts()
        titleLabel.translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            titleLabel.leadingAnchor.constraint(equalTo: contentView.leadingAnchor, constant: 16),
            titleLabel.trailingAnchor.constraint(equalTo: contentView.trailingAnchor, constant: -16),
            titleLabel.topAnchor.constraint(equalTo: contentView.topAnchor, constant: 8),
            titleLabel.bottomAnchor.constraint(equalTo: contentView.bottomAnchor, constant: -8)
        ])
    }
    
    func configure(with text: String) {
        titleLabel.text = text
    }
}
```

## 추가 자료

- [Sandbird Repository](https://github.com/sendbird/sendbird-uikit-ios)
- [관련 학습공유 노션](https://gorgeous-tibia-3b6.notion.site/View-feat-Sendbird-83eafb6fca2e41b388b5ee5f93a47eb8?pvs=4)