> - https://github.com/WICG/soft-navigations

## Overview
"Soft Navigation"은 History API 또는 새로운 Navigation API를 사용하는 JS 기반의 same-document navigation으로, 사용자 제스처에 의해 트리거되어 이전 컨텐츠와 사용자에게 표시된 URL을 수정하고 DOM을 수정합니다.

PerformanceTimeline#168는 Soft Navigation에 대한 성능 지표를 더 잘 리포트할 수 있기를 바라는 희망을 간추려서 설명합니다. Soft Navigation을 탐지하기 위한 휴리스틱은 개발자가 SPA의 성능 지표를 측정하고 사용자에게 이익이 되도록 최적화할 수 있습니다.