> - [Prioritized Task Scheduling API](https://developer.mozilla.org/en-US/docs/Web/API/Prioritized_Task_Scheduling_API)
> - https://github.com/WICG/scheduling-apis/blob/main/explainers/prioritized-post-task.md

> [setImmediate](https://developer.mozilla.org/en-US/docs/Web/API/Window/setImmediate) 스펙도 `setTimeout`으로 처리하는 것보다 더 빠른 성능 내도록 설계되었지만 해당 스펙은 2011에 MS 직원 2명의 발의했고 Edge에서만 잠깐 지원되었음. core-js에 polyfill로 구현됨

- MVP API인 postTask API는 inter-frame의 사용자가 지정할 수 있는 task queue인 scheduler task queue가 생긴 것에 의미가 있음
- MVP API 다음 스펙인 비동기 요청의 우선순위, 써드파티 라이브러리 컨트롤, DOM 조작 우선순위 등과 같은 스펙이 도입되면 좀 더 유용할듯

---

## 모티브: 메인 스레드 경합
애플리케이션은 페이지 로드 중이나 사용자 조작 등 다양한 포인트에서 메인 스레드 경합이 발생할 수 있습니다.
이 현상은 응답성과 지연 측면에서 사용자 경험에 악영향을 미칠 수 있습니다.
예를 들어 바쁜 메인 스레드는 브라우저가 입력을 처리할 수 없도록 함으로써 응답성이 저하될 수 있습니다.
마찬가지로 작업(페치 완료, 렌더링 등)에서는 경쟁 중에 큰 큐잉 시간이 발생할 수 있으며, 이로 인해 작업 지연이 증가하고 사용자 경험이 저하될 수 있습니다.

순간검색 애플리케이션을 보면 사용자가 검색 상자에 입력하면 사용자에게 반응해야 합니다. 동시에 페이지 상의 애니메이션을 원활하게 렌더링해야 하며 검색 결과 취득과 준비, 페이지 갱신 작업도 신속하게 진행해야 합니다.
앱 개발자에게는 마감일이 있으며, 메인 스레드에서 장시간 실행되는 스크립트 작업을 고칠 수 없는 상황이 발생하여 입력, 애니메이션 렌더링 또는 검색 결과 업데이트에 응답성 문제가 발생합니다.

맵 애플리케이션에서의 핀치 줌도 하나의 예입니다. 앱은 지속적으로 입력에 응답하고 렌더링을 업데이트하며 표시되는 새로운 컨텐츠를 가져와야 합니다. 순간검색 예와 마찬가지로 스크립트 작업을 장시간 수행하면 다른 작업이 차단되어 애플리케이션이 지연될 수 있습니다.