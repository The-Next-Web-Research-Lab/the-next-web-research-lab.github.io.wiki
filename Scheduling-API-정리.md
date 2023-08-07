---
title: Scheduling API
---

# Scheduling API
## 스케줄링이란?
메인 스레드는 렌더링, 네트워트 응답, GC 등 다양한 역할을 수행합니다.
메인 스레드에 많은 작업들이 예약되며 웹 사이트의 성능과 사용성 경험이 저하됩니다. 그래서 우선 순위가 다른 작업을 효율적으로 등록하고 제어하기 위해 스케줄링을 합니다.

## 브라우저 지원 범위
- 지원 브라우저: Chrome / Edge / Opera
- 미지원 브라우저: Firefox / Safari
- [Browser compatibility](https://developer.mozilla.org/en-US/docs/Web/API/Prioritized_Task_Scheduling_API#browser_compatibility)

## 네이티브 스케줄링 API가 필요한 이유?

## Scheduling API 기능