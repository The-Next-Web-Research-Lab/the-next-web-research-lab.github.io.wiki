> - https://github.com/WICG/soft-navigations

## Overview
"Soft Navigation"은 History API 또는 새로운 Navigation API를 사용하는 JS 기반의 same-document navigation으로, 사용자 제스처에 의해 트리거되어 이전 컨텐츠와 사용자에게 표시된 URL을 수정하고 DOM을 수정합니다.

PerformanceTimeline#168는 Soft Navigation에 대한 성능 지표를 더 잘 리포트할 수 있기를 바라는 희망을 간추려서 설명합니다. Soft Navigation을 탐지하기 위한 휴리스틱은 개발자가 SPA의 성능 지표를 측정하고 사용자에게 이익이 되도록 최적화할 수 있습니다.

## Motivation
왜 우리는 Soft Navigation을 웹상에 노출시키려고 할까요?

몇 가지 이유:
- 개발자들은 다양한 성능 항목을 특정 "Soft Navigation" URL에 귀속시키고자 합니다. 예를 들어, 하나의 URL에서 발생하는 레이아웃 시프트는 현재 해당 랜딩 페이지에 귀속될 수 있으며, 이로 인해 잘못된 속성이 발생하고 실제 원인을 찾고 해결하는 데 어려움이 있습니다.
- 개발자들은 Soft Navigation을 위한 다양한 "Load" 성능 항목을 받기를 원합니다. 특히, 페인트 타이밍 항목은 그러한 내비게이션에 원하는 것으로 보입니다.

사용자의 관점에서, 사용자들은 방문한 사이트의 아키텍처에 신경 쓰지는 않지만, 사용자들은 속도에는 신경을 쓸 것입니다. 이 사양에서는 측정이 사용자 경험과 일치할 수 있게 하여, SPA 사이트가 빠르게 개선되어 사용자 경험을 향상될 것을 기대합니다.