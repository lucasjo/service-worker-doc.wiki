# concepts 
Service Worker 는 출발지와 경로의 대해 등록된 이벤트 중심 Worker 이다. 관련 Web 페이지 나 사이트를 제어하고 탐색 및 자원 요청을 인터셉트하거나 변경하거나 자원을 매우 세밀하게 캐싱하여 응용 프로그램의 동작을 완전하게 제어 할 수 있도록하는 JavaScript 파일의 형식을 취합니다 특정 상황 (가장 명백한 것은 네트워크를 사용할 수 없을 때이다).
Service Worker는 Worker Context에서 실행이 됩니다. 따라서 DOM 액세스가 없고 앱을 구동하는 기본 자바스크트와 다른 스레드에서 실행이 됩니다.

Service Worker는 비동기로 설계되었습니다.결과적으로 동기식 XHR 및 localStorge 같은 API는 Service Worker 내에서는 사용을 하지 못한다.

Service Worker는 보안적인 이유로 HTTPS 에서만 실행이 된다. 네트워크 요청을 수정하게 되면 중간에 요청을 가로채는것을 막을 수 없게 된다. FireFox에서는 Service Worker API도 숨겨져 있어 개인 브라우징 모드에서는 사용을 할 수 없게 된다.

Serivce Worker는 Promise 사용을 이상적으로 본다.

## Regist