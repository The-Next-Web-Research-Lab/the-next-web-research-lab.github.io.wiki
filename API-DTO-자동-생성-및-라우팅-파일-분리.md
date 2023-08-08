# Swagger 문서에 정의된 DTO 코드 자동 생성하기
## 서론
이 글은 TypeScript와 Swagger를 사용하는 프로젝트 사례를 소개합니다.

REST API를 사용하기 전에 Swagger 문서를 보고 DTO 파일을 정의하곤 합니다. 
수동으로 DTO 파일을 작성 가능하지만 오픈 소스를 활용해서 자동화하면
별도로 코딩룰을 정의할 필요 없고, DTO가 변경되었을때 쉽게 변경할 수 있습니다.

이 글을 통해서 Swagger 문서에 정의된 DTO를 자동으로 생성하는 방법과 큰 규모 프로젝트에서 개발 생성성을 위해 라우팅 파일을 번들링하는 방법을 소개합니다.

## Swagger 문서에 정의된 DTO 자동 생성
우선 사례를 소개하고 실제로 동작하는 코드를 소개하겠습니다.

Swagger 문서의 DTO는
[`swagger-typescript-api`](https://www.npmjs.com/package/swagger-typescript-api) 를 사용하면 자동으로 프로젝트의 TypeScript 파일로 생성할 수 있습니다. 도입 초기에는 DTO를 단일 파일로 관리해서 Git diff가 많아지고 추가/수정된 DTO를 파악하기 힘들었습니다.

옵션을 적절하게 사용하면 파일을 분리해서 쉽게 관리할 수 있습니다. 프로젝트에서 사용할 때 `package.json`에 정의해서 사용했는데, 명령어와 옵션을 다음과 같습니다.

```
swagger-typescript-api -p {Swagger JSON 주소} -o ./src/api/apiRouteTypes --no-client --route-types --modular --sort-types
```

- `-p`는 swagger의 json 파일 주소를 설정합니다.
- `-o`는 프로젝트 내에서 swagger DTO 파일을 저장할 위치를 설정합니다.
- `--no-client`는 오픈 소스를 실행하면 API를 요청하는 JS 코드가 생성되는 데 이를 방지합니다.
- `--route-types`는 API 라우트 경로를 각각 namespace를 분리해서 정의합니다.
- `--modular`는 DTO 중에서 API 라우트에서 공통으로 사용하는 파일을 `data-contracts.ts` 파일로 분리할 지 설정합니다.
- `--sort-types`는 DTO를 정렬해서 정의합니다.

### 환경 설정 및 샘플 코드
```
$ npm init
$ npm install -D swagger-typescript-api
```

## 라우트 파일 분리
현업에서는 기능 별로 담당자가 다를 때가 있는데, 이때 기능별로 REST API가 다를때가 있습니다. 공통 DTO 파일은 동료들과 같은 저장소를 사용할 때 저장소 파일에서 충돌 문제가 발생되곤합니다. 때문에 코드 머지를 하거나 Pull Request에서 충돌 문제를 수동으로 해결하는 경우가 발생합니다.

이 문제를 해결하기 위해 [`dts-bundle-generator`](https://www.npmjs.com/package/dts-bundle-generator)를 사용해서 라우트 DTO 각각 번들링합니다. 하지만 번들링 파일은 Declaration File 문법을 사용하고 라우트 DTO는 TypeScript 문법을 사용합니다. 
때문에 번들링을 하기 위해서는 nodejs 스크립트로 번들링 코드의 조정이 필요합니다.

```
- export declare namespace 제거: TS에서 미사용
- export declare type ⇒ export type
```

## 마치며
오픈 소스를 활용해서 생성된 TypeScript 코드는 현재 프로젝트의 코딩룰과 다르게 설정되어 있을 수 있다.
Swagger의 DTO 파일을 자동 생성할 때 eslint, prettier 명령어를 사용하면 쉽게 해결할 수 있다.