# SwiftLint

## 제거하는 룰 (disabled_rules)
- [trailing_whitespace](https://realm.github.io/SwiftLint/trailing_whitespace.html)
- [line_length](https://realm.github.io/SwiftLint/line_length.html)

## 추가 룰 (opt_in_rules)
- [empty_count](https://realm.github.io/SwiftLint/empty_count.html)
- [empty_string](https://realm.github.io/SwiftLint/empty_string.html)
- [sorted_imports](https://realm.github.io/SwiftLint/sorted_imports.html)
- [trailing_closure](https://realm.github.io/SwiftLint/trailing_closure.html)
- [vertical_whitespace_between_cases](https://realm.github.io/SwiftLint/vertical_whitespace_between_cases.html)
- [yoda_condition](https://realm.github.io/SwiftLint/yoda_condition.html)

## 커스텀 룰 (custom_rules)

```
custom_rules:
  no_print_statements:
    name: "나야 프린트..."
    regex: "print\\s*\\(.*\\)"
    message: "You should remove print statements."
    severity: warning
```

# Code Formatting

## 추가 룰 (opt_in_rules)

- [blankLineAfterSwitchCase](https://github.com/nicklockwood/SwiftFormat/blob/main/Rules.md#blankLineAfterSwitchCase)
- [blockComments](https://github.com/nicklockwood/SwiftFormat/blob/main/Rules.md#blockComments)
- [markTypes](https://github.com/nicklockwood/SwiftFormat/blob/main/Rules.md#markTypes)
- [noExplicitOwnership](https://github.com/nicklockwood/SwiftFormat/blob/main/Rules.md#noExplicitOwnership)
- [redundantProperty](https://github.com/nicklockwood/SwiftFormat/blob/main/Rules.md#redundantProperty)
- [sortSwitchCases](https://github.com/nicklockwood/SwiftFormat/blob/main/Rules.md#sortSwitchCases)
- [wrapEnumCases](https://github.com/nicklockwood/SwiftFormat/blob/main/Rules.md#wrapEnumCases)

# Code 컨벤션

- 프로토콜 네이밍
  - 형용사? 명사? impl?
- 변수 네이밍
  - 예시) Bool, is붙이기
  - 예시) 레이아웃 잡는 함수명 등등