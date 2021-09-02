## 커밋 메세지 룰

### 예시

    type : (#이슈번호) subject
    body (option)

### 내용

| Header   | Contents                          |
| -------- | --------------------------------- |
| feat     | 새로운 기능 추가                  |
| fix      | 버그 수정                         |
| docs     | 문서 수정                         |
| style    | 코드 포맷팅, 코드변경이 없는 경우 |
| refactor | 코드 리펙토링                     |

## 브렌치 룰

- main : 배포용
- developer : 개발 코드
- backend : 벡엔드 개발 코드
- frontend : 프론트엔드 개발 코드
- feat-(position) : (name) : 기능 개발 <br>
  ex) feat-f : map, feat-b : api
- ARProject : AR 개발 코드