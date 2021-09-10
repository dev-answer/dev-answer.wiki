## 일반 규칙
- PR은 클라이언트 서버를 통합해서 날린다.
- 머지는 두 명 이상 어프루브 해야 가능하다.

## 코드 스타일
- graphQL query문은 컴포넌트 밖으로 뺀다.
- 컴포넌트는 Arrow Function로 작성한다.
- 스타일드 컴포넌트 사이는 개행한다.
- type은 `src/types/*`에서 관리한다.

## 명명기법
- 레이아웃이나 스타일을 잡는 컴포넌트명은 ~Area를 사용한다.
- 매개변수의 타입명은 ~Input, ~Payload를 최대한 따른다.
- `findOne(ByXXId)`, `findMany(ByXXId)`

## 기타
- 서버 리스폰스 공통 타입 정의
  ```ts
  interface ResponseDTO<T> {
    data: T | null
    status: number
    message: string
  }
  ```




<br /><br /><br /><br />
Last updated 2021.08.21