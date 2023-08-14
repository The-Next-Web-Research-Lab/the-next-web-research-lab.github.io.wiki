
## TypeScript
##### 1. TypeScript의 Type Guard에 대해 설명해주세요
- 어떠한 type guard를 사용했는지 설명해주세요
  - typeof(Primitive 타입), instanceof(Error 구분 시), in operator(객체 프로퍼티 유무로 처리), literal(객체 프로퍼티가 같고 타입이 다른 경우), custom Type Guard
##### 2. JavaScript 프로젝트를 TypeScript 프로젝트로 이전해본 경험이 있나요?
- 설정과정 - babel 또는 webpack
- 어떻게 마이그레이션을 진행했나요?
- 이슈가 있었다면, 어떻게 해결했나요?
##### 3. 서버에서 내려주는 객체의 프로퍼티를 코드의 실행 시점에서만 알 수 있는 경우(동적 속성을 갖는 타입), 해결방법을 설명해주세요.
- 인덱스 시그니처(index signature)를 사용한 인덱서블 타입을 이용
##### 4. 특정 T에 따라 다른 타입의 객체(혹은 프로퍼티)를 사용하는 방법에 대해 설명해주세요.
- conditional type(T extends string ? AType : BType)
##### 5. 서브타입과 슈퍼타입에 대해 설명해주세요.
- 모든 타입의 서브타입은 어떤 타입인가요(never)
  - never를 어떤식으로 활용할 수 있을까요?(if, else if, else에서 마지막 else. 또는 switch와 default never, 등등)
- 모든 타입의 슈퍼타입은 어떤 타입인가요(any)
##### 6. optional type을 대체할 수 있는 방법을 설명해주세요.
- Union Type 사용한 경험

##### 7. TypeScript의 동작 원리를 설명해주세요
- 타입은 언제 검사할까요?

##### 8. TypeScript를 사용한 이유에 대해 설명해주세요

##### 9. TypeScript 사용시 장/단점에 설명해주세요
