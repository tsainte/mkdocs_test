---
title: Clean Architecture on iOS
---

Clean Architecture is a software design philosophy that separates the concerns of your application into layers, making your code more maintainable, testable, and independent of frameworks. When applied to iOS development, it creates a robust foundation for scalable apps.

## What is Clean Architecture?

Clean Architecture, popularized by Robert C. Martin (Uncle Bob), organizes code into concentric circles or layers, with dependencies pointing inward. Each layer has a specific responsibility and communicates through well-defined interfaces.

## Architecture Layers

```mermaid
graph TB
    subgraph "Presentation Layer"
        UI[UIViewController/Views<br/>SwiftUI Views]
        VM[ViewModels/Presenters]
    end
    
    subgraph "Domain Layer"
        Entities[Entities<br/>Business Models]
        UseCases[Use Cases<br/>Business Logic]
        Protocols[Repository Protocols<br/>Interfaces]
    end
    
    subgraph "Data Layer"
        Repositories[Repository Implementations]
        DataSources[Data Sources<br/>API, Database, Cache]
    end
    
    subgraph "Frameworks"
        UIKit[UIKit/SwiftUI]
        CoreData[CoreData/Realm]
        Network[URLSession/Alamofire]
    end
    
    UI --> VM
    VM --> UseCases
    UseCases --> Protocols
    Repositories --> Protocols
    Repositories --> DataSources
    DataSources --> CoreData
    DataSources --> Network
    UI --> UIKit
    UseCases --> Entities
    
    style Entities fill:#e1f5ff
    style UseCases fill:#fff4e1
    style Protocols fill:#ffe1f5
    style Repositories fill:#e1ffe1
```

> [!tip] Dependency Rule
> The most important rule in Clean Architecture is the **Dependency Rule**: dependencies should point inward. Outer layers can depend on inner layers, but inner layers must never depend on outer layers. This ensures that business logic remains independent of UI, frameworks, and databases.

## The Three Main Layers

### 1. Presentation Layer

The Presentation Layer contains everything the user sees and interacts with. In iOS, this typically includes:

- `UIViewController` or SwiftUI views
- ViewModels or Presenters
- UI-specific models (ViewModels)
- UI state management

```swift
// Example ViewModel
class UserListViewModel {
    private let fetchUsersUseCase: FetchUsersUseCase
    
    @Published var users: [UserViewModel] = []
    @Published var isLoading = false
    @Published var errorMessage: String?
    
    init(fetchUsersUseCase: FetchUsersUseCase) {
        self.fetchUsersUseCase = fetchUsersUseCase
    }
    
    func loadUsers() {
        isLoading = true
        fetchUsersUseCase.execute { [weak self] result in
            DispatchQueue.main.async {
                self?.isLoading = false
                switch result {
                case .success(let users):
                    self?.users = users.map { UserViewModel(from: $0) }
                case .failure(let error):
                    self?.errorMessage = error.localizedDescription
                }
            }
        }
    }
}
```

### 2. Domain Layer

The Domain Layer is the heart of your application. It contains:

- **Entities**: Pure business objects (no framework dependencies)
- **Use Cases**: Business logic that orchestrates operations
- **Repository Protocols**: Interfaces that define data operations

```swift
// Entity (Pure Swift, no dependencies)
struct User {
    let id: UUID
    let name: String
    let email: String
}

// Use Case
class FetchUsersUseCase {
    private let repository: UserRepositoryProtocol
    
    init(repository: UserRepositoryProtocol) {
        self.repository = repository
    }
    
    func execute(completion: @escaping (Result<[User], Error>) -> Void) {
        repository.fetchUsers(completion: completion)
    }
}

// Repository Protocol
protocol UserRepositoryProtocol {
    func fetchUsers(completion: @escaping (Result<[User], Error>) -> Void)
    func saveUser(_ user: User, completion: @escaping (Result<Void, Error>) -> Void)
}
```

> [!hint] Keep Domain Pure
> The Domain layer should have **zero dependencies** on frameworks, UI libraries, or databases. This makes it completely testable and independent. Use protocols to invert dependencies.

### 3. Data Layer

The Data Layer implements the repository interfaces defined in the Domain layer:

- Repository implementations
- Data source abstractions (API, Database, Cache)
- Data transfer objects (DTOs) for network/database mapping

```swift
// Repository Implementation
class UserRepository: UserRepositoryProtocol {
    private let apiService: APIServiceProtocol
    private let cache: CacheProtocol
    
    init(apiService: APIServiceProtocol, cache: CacheProtocol) {
        self.apiService = apiService
        self.cache = cache
    }
    
    func fetchUsers(completion: @escaping (Result<[User], Error>) -> Void) {
        // Check cache first
        if let cachedUsers = cache.getUsers() {
            completion(.success(cachedUsers))
            return
        }
        
        // Fetch from API
        apiService.fetchUsers { [weak self] result in
            switch result {
            case .success(let userDTOs):
                let users = userDTOs.map { User(from: $0) }
                self?.cache.saveUsers(users)
                completion(.success(users))
            case .failure(let error):
                completion(.failure(error))
            }
        }
    }
    
    func saveUser(_ user: User, completion: @escaping (Result<Void, Error>) -> Void) {
        let userDTO = UserDTO(from: user)
        apiService.saveUser(userDTO, completion: completion)
    }
}
```

> [!tip] Repository Pattern
> Repositories abstract away the details of where data comes from. Your business logic doesn't care if data comes from a REST API, a local database, or a cache. The repository handles all the coordination.

## Dependency Injection

Dependency Injection is crucial for Clean Architecture. It allows you to:

- Test components in isolation
- Swap implementations easily
- Follow the Dependency Inversion Principle

```swift
// Example: Manual Dependency Injection
class AppCoordinator {
    func createUserListViewController() -> UIViewController {
        // Data Layer
        let apiService = APIService()
        let cache = UserCache()
        let repository = UserRepository(apiService: apiService, cache: cache)
        
        // Domain Layer
        let fetchUsersUseCase = FetchUsersUseCase(repository: repository)
        
        // Presentation Layer
        let viewModel = UserListViewModel(fetchUsersUseCase: fetchUsersUseCase)
        return UserListViewController(viewModel: viewModel)
    }
}

// For testing, you can inject mock implementations
class MockUserRepository: UserRepositoryProtocol {
    var mockUsers: [User] = []
    
    func fetchUsers(completion: @escaping (Result<[User], Error>) -> Void) {
        completion(.success(mockUsers))
    }
    
    func saveUser(_ user: User, completion: @escaping (Result<Void, Error>) -> Void) {
        completion(.success(()))
    }
}
```

> [!hint] Use Dependency Injection Containers
> For larger projects, consider using a DI framework like Swinject or a simple container pattern. This makes dependency management more scalable and reduces boilerplate code.

## Benefits of Clean Architecture

1. **Independence**: Business logic is independent of frameworks and UI
2. **Testability**: Easy to unit test business logic without UI or database
3. **Flexibility**: Swap implementations (e.g., change API clients) without touching business logic
4. **Maintainability**: Clear separation of concerns makes code easier to understand
5. **Scalability**: Structure supports growth as your app becomes more complex

## Common Patterns in iOS Clean Architecture

### MVVM + Clean Architecture

```swift
// ViewModel coordinates between View and Use Cases
class ArticleListViewModel: ObservableObject {
    private let fetchArticlesUseCase: FetchArticlesUseCase
    
    @Published var articles: [ArticleViewModel] = []
    @Published var state: ViewState = .idle
    
    enum ViewState {
        case idle
        case loading
        case loaded
        case error(String)
    }
    
    func loadArticles() {
        state = .loading
        fetchArticlesUseCase.execute { [weak self] result in
            DispatchQueue.main.async {
                switch result {
                case .success(let articles):
                    self?.articles = articles.map { ArticleViewModel(from: $0) }
                    self?.state = .loaded
                case .failure(let error):
                    self?.state = .error(error.localizedDescription)
                }
            }
        }
    }
}
```

> [!tip] Combine Framework
> Swift's Combine framework works excellently with Clean Architecture. Use `Publisher` types in your use cases and observe them in ViewModels. This creates a reactive, testable architecture.

## Testing Strategy

With Clean Architecture, testing becomes straightforward:

```swift
// Test Use Case with Mock Repository
class FetchUsersUseCaseTests: XCTestCase {
    func testFetchUsersSuccess() {
        // Given
        let mockRepository = MockUserRepository()
        mockRepository.mockUsers = [User(id: UUID(), name: "Test", email: "test@example.com")]
        let useCase = FetchUsersUseCase(repository: mockRepository)
        
        // When
        var result: Result<[User], Error>?
        let expectation = expectation(description: "Fetch users")
        useCase.execute { res in
            result = res
            expectation.fulfill()
        }
        
        waitForExpectations(timeout: 1.0)
        
        // Then
        XCTAssertNotNil(result)
        if case .success(let users) = result {
            XCTAssertEqual(users.count, 1)
            XCTAssertEqual(users.first?.name, "Test")
        } else {
            XCTFail("Expected success")
        }
    }
}
```

> [!hint] Test Layers Independently
> You can test each layer independently:
> - Domain layer: Test use cases with mock repositories
> - Data layer: Test repositories with mock API services and databases
> - Presentation layer: Test ViewModels with mock use cases

## Learning Resources

Here are some excellent video resources to deepen your understanding:

![Clean Architecture iOS - Uncle Bob](https://www.youtube.com/watch?v=o_TH-Y78tt4)

![Clean Architecture in iOS - Essential Developer](https://www.youtube.com/watch?v=k0qwT2nSO40)

## Best Practices

> [!tip] Start Small
> Don't try to implement Clean Architecture everywhere at once. Start with one feature, learn from it, then gradually apply the pattern to other parts of your app.

> [!warning] Avoid Over-Engineering
> Clean Architecture is powerful, but don't over-engineer simple features. Use it where the complexity justifies the structure. A simple static view might not need a full Clean Architecture setup.

> [!hint] Use Protocols Extensively
> Protocols are your best friend in Clean Architecture. They enable dependency inversion and make testing easy. Define protocols in the Domain layer, implement them in the Data layer.

> [!tip] Keep Entities Simple
> Domain entities should be simple, pure Swift structs or classes. They shouldn't contain any framework-specific code or business logic (that goes in Use Cases).

## Related Topics

- [[Swift Classes and Structures]]
- [[Swift Protocols and Extensions]]
- [[Swift Functions and Closures]]

---

> [!quote]
> "The architecture is not about frameworks. It's about your use cases. It's about your business logic." - Robert C. Martin

