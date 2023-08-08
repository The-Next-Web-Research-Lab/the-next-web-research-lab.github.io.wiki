> https://github.com/ChoDragon9/resume/blob/master/%EC%82%AC%EC%9D%B4%EC%96%B4%ED%8B%B0%20%EC%88%98%ED%96%89%EC%97%85%EB%AC%B4.md#%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8

- swagger-typescript-api와 dts-bundle-generator 사용 후 TS와 Declaration File 문법 보정
  - export declare namespace 제거: TS에서 미사용
  - export declare type ⇒ export type

- swagger-typescript-api를 사용할 때는 옵션 적절하게 잘 사용해야함
- swagger-typescript-api -p [https://api-dev.ciety.dev/api-json](https://api-dev.ciety.dev/api-json) -o ./src/api/apiRouteTypes --no-client --route-types --modular --sort-types
- 코드 크롤링 및 생성 후 코드 정리는 prettier 사용하는게 심플함