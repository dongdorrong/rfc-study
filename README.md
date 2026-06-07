# RFC 7231 DevOps 관점 정리

> 작성일: 2026-06-07  
> 원문 크롤링 경로: <https://datatracker.ietf.org/doc/html/rfc7231>  
> 로컬 원문: `rfc7231.datatracker.html`, `rfc7231.txt`  
> 참고: RFC 7231은 2014년 문서이며, 현재는 RFC 9110(HTTP Semantics)이 이를 대체한다. 다만 현업 문서, 프록시 설정, 라이브러리 주석, 장애 분석 자료에는 여전히 RFC 7231 기준 표현이 많이 남아 있다.

## 결론

인프라 중심으로 커리어를 시작했더라도 RFC 7231의 핵심은 알아두는 편이 맞다. 전부 외울 필요는 없지만, HTTP 메서드의 의미, 상태 코드의 책임 경계, 캐시와 재시도 조건, 프록시/게이트웨이에서 헤더가 바꾸는 동작은 DevOps 업무와 직접 연결된다.

특히 Kubernetes Ingress, API Gateway, Nginx, Envoy, ALB, CDN, WAF, 서비스 메시, 헬스 체크, 배포 중 트래픽 전환을 다룬다면 RFC 7231은 "애플리케이션 개발자만 보는 문서"가 아니다. 장애가 났을 때 502와 504를 구분하고, POST 재시도를 막고, Vary 누락으로 캐시 오염을 피하고, Server/User-Agent 노출을 줄이는 판단의 기준이 된다.

## 먼저 읽을 범위

| 우선순위 | RFC 7231 절 | DevOps에서 필요한 이유 |
| --- | --- | --- |
| 1 | 4.2 Safe / Idempotent / Cacheable Methods | 재시도 정책, 헬스 체크, 자동화 호출 안정성의 기준 |
| 1 | 4.3 Method Definitions | GET/POST/PUT/DELETE/OPTIONS/CONNECT/TRACE를 프록시와 게이트웨이가 어떻게 취급해야 하는지 판단 |
| 1 | 6 Response Status Codes | 장애 원인 분리, SLO 알림, upstream/app/proxy 책임 구분 |
| 1 | 7.1 Location / Retry-After / Vary | 리다이렉트, 과부하 제어, CDN/프록시 캐시 키 설계 |
| 2 | 3 Representations / Content Negotiation | Content-Type, Content-Encoding, Accept-Encoding, 언어/압축 variant 운영 |
| 2 | 5 Request Header Fields | User-Agent, Accept, Expect, 인증/협상 헤더가 라우팅과 캐시에 미치는 영향 |
| 2 | 9 Security Considerations | URI 민감정보, 제품 정보 노출, fingerprinting, injection 방어 |
| 낮음 | ABNF, IANA registry, MIME appendix | 프로토콜 구현체를 만들거나 표준 문서를 쓸 때 필요 |

## HTTP를 보는 운영자 관점

RFC 7231의 중심 모델은 단순하다.

| 개념 | 의미 | 운영에서 보는 위치 |
| --- | --- | --- |
| Resource | URI로 식별되는 대상 | `/api/orders/123`, `/healthz`, `/metrics` |
| Representation | 리소스의 현재 표현 | JSON, HTML, gzip된 응답, 언어별 응답 |
| Method | 클라이언트의 의도 | GET 조회, POST 처리 요청, PUT 교체, DELETE 연결 제거 |
| Status code | 요청 처리 결과를 기계가 읽는 신호 | 2xx 성공, 3xx 이동, 4xx 클라이언트 문제, 5xx 서버 문제 |
| Header | 메서드/상태 코드 의미를 보강하는 메타데이터 | Location, Retry-After, Vary, Content-Type, User-Agent |

DevOps가 자주 만지는 로드밸런서, 프록시, API Gateway, CDN은 대부분 이 의미론을 보고 동작한다. 즉, HTTP를 "포트 80/443으로 지나가는 문자열"로 보면 운영 중 판단이 흔들린다.

## 메서드 의미론

### Safe methods

Safe method는 클라이언트가 리소스 상태 변경을 요청하지 않는 메서드다. RFC 7231 기준으로 GET, HEAD, OPTIONS, TRACE가 여기에 속한다.

운영 적용:

- 헬스 체크는 GET 또는 HEAD로 만들고, 호출 자체가 DB write, 큐 publish, 세션 갱신을 만들지 않게 한다.
- GET 요청으로 상태를 바꾸는 API는 crawler, prefetcher, CDN, 브라우저 재시도에 의해 의도치 않은 변경을 만들 수 있다.
- TRACE는 safe로 분류되지만 보안상 비활성화하는 경우가 많다. 외부 트래픽 경계에서는 기본 차단 대상으로 본다.

### Idempotent methods

Idempotent method는 같은 요청을 여러 번 보내도 "의도된 효과"가 한 번 보낸 것과 같아야 하는 메서드다. GET, HEAD, OPTIONS, TRACE, PUT, DELETE가 해당한다. POST는 기본적으로 idempotent가 아니다.

운영 적용:

- 네트워크 오류, upstream reset, 502/503/504 후 자동 재시도는 기본적으로 idempotent method에만 적용한다.
- POST를 재시도해야 한다면 애플리케이션이 `Idempotency-Key` 같은 중복 방지 계약을 제공해야 한다.
- "idempotent"는 로그, 과금 시도, audit record 같은 부수효과가 전혀 없다는 뜻이 아니다. 인프라 재시도 정책은 비즈니스 중복 처리와 함께 설계해야 한다.
- PUT은 클라이언트가 대상 URI를 알고 그 상태를 교체할 때 맞고, 서버가 새 URI를 정하거나 작업을 처리하는 형태라면 POST가 더 자연스럽다.

### Cacheable methods

RFC 7231은 GET, HEAD, POST를 cacheable로 정의하지만, 일반적인 캐시는 대부분 GET과 HEAD 중심으로 구현된다.

운영 적용:

- CDN/프록시 캐시는 GET/HEAD를 기본 대상으로 보고 `Cache-Control`, `Vary`, 인증 헤더, 쿠키 사용 여부를 함께 검토한다.
- PUT/DELETE 성공 응답이 캐시를 통과하면 같은 URI의 기존 캐시가 무효화될 수 있다는 점을 고려한다.
- POST 캐싱은 표준상 가능하더라도 중간 장비와 클라이언트 호환성을 확인하지 않았다면 의존하지 않는다.

## 주요 메서드별 운영 포인트

| Method | 핵심 의미 | DevOps 체크 |
| --- | --- | --- |
| GET | 리소스 표현 조회 | 헬스 체크, 캐시, CDN, read-only 트래픽 기준. body를 기대하는 GET 설계는 피한다. |
| HEAD | GET과 같은 메타데이터 조회, body 없음 | 대용량 응답 확인, readiness/uptime probe, object 존재 확인에 유용. |
| POST | 대상 리소스가 payload를 자체 의미로 처리 | 주문 생성, 작업 제출, 로그인처럼 중복 위험이 있는 요청. 자동 재시도 주의. |
| PUT | 알려진 대상 URI의 상태를 요청 payload로 교체 | IaC 스타일 API, 객체 업로드, 설정 교체. 200/201/204 응답 계약 확인. |
| DELETE | 대상 URI와 현재 기능의 연결 제거 요청 | body 의미가 정의되어 있지 않으므로 DELETE body에 의존하지 않는다. |
| CONNECT | 프록시에게 터널 생성을 요청 | egress proxy, TLS 터널, allowlist, 포트 제한, 감사 로그가 중요. |
| OPTIONS | 대상 리소스의 통신 옵션 확인 | CORS preflight, API method discovery, 405/Allow와 함께 게이트웨이 정책 확인. |
| TRACE | 요청 메시지 loop-back 진단 | 외부 노출 비권장. 보안 baseline에서 차단 여부를 점검한다. |

## 상태 코드 운영 해석

상태 코드는 장애 분류의 언어다. RFC 7231은 클라이언트가 모르는 상태 코드라도 첫 자리의 class는 이해해야 한다고 설명한다. 운영 대시보드도 이 class 기준을 기본 축으로 삼는 것이 좋다.

| Class | 의미 | 운영 해석 |
| --- | --- | --- |
| 1xx | 임시 응답 | Expect/continue, 프로토콜 전환 과정. 프록시가 잘 전달하는지 확인. |
| 2xx | 요청 수신, 이해, 수락 성공 | 성공률 SLI의 기본. 202는 "완료"가 아니라 "접수"로 본다. |
| 3xx | 추가 동작 필요 | 리다이렉트 루프, HTTP->HTTPS 전환, POST method 보존 여부 확인. |
| 4xx | 요청 문제 또는 처리 불가 | 보통 클라이언트/호출자 책임이지만 WAF, 라우팅, 인증 설정 오류도 포함될 수 있다. |
| 5xx | 유효해 보이는 요청 처리 실패 | 애플리케이션, upstream, gateway, 과부하, timeout을 분리해야 한다. |

### 자주 보는 코드

| 코드 | 운영 판단 |
| --- | --- |
| 200 OK | 일반 성공. API에서는 payload schema와 함께 봐야 한다. |
| 201 Created | 새 리소스 생성. `Location` 헤더가 있으면 생성된 리소스 추적에 사용한다. |
| 202 Accepted | 비동기 작업 접수. 완료 상태 조회 URI, 큐 지연, worker 장애까지 관찰해야 한다. |
| 204 No Content | 성공했지만 body 없음. 헬스 체크나 DELETE 성공 응답에 자주 쓴다. |
| 301/302 | 영구/임시 이동. 오래된 클라이언트와 일부 도구에서 method 변경 이슈가 생길 수 있다. |
| 303 | POST 후 결과 조회 URI로 보내는 패턴에 적합하다. |
| 307 | 임시 이동이지만 method를 유지해야 하는 경우에 쓴다. |
| 400 | 문법/요청 형식 문제. API Gateway request validation, body parser, header size를 확인한다. |
| 403 | 인증은 됐거나 인증과 무관하게 허용하지 않음. IAM, WAF, ACL, mTLS 정책을 확인한다. |
| 404 | 없음. RFC상 기본 캐시 가능 코드에 포함되므로 CDN에서 의도치 않게 오래 남지 않게 한다. |
| 405 | method 불허. `Allow` 헤더와 게이트웨이 method allowlist를 같이 확인한다. |
| 408 | 서버가 요청 대기를 포기. client timeout, keep-alive, slow request를 본다. |
| 409 | 현재 상태와 충돌. 동시 업데이트, optimistic lock, 배포 중 schema mismatch를 의심한다. |
| 410 | 의도적으로 사라진 리소스. 404보다 영구 제거 신호가 강하고 기본 캐시 가능하다. |
| 413 | payload가 너무 큼. Ingress/Nginx/ALB/API Gateway/body parser 제한을 맞춘다. 일시 조건이면 `Retry-After`를 고려한다. |
| 414 | URI가 너무 김. 잘못된 GET 변환, redirect loop, 공격성 요청을 확인한다. |
| 415 | media type 미지원. `Content-Type`, `Content-Encoding`, gateway transform 정책을 확인한다. |
| 500 | 애플리케이션이 예상 못 한 조건을 만남. app log와 trace 우선. |
| 501 | method나 기능 미지원. 프록시가 낯선 method를 막는지, app route가 없는지 확인한다. |
| 502 | gateway/proxy가 upstream으로부터 유효하지 않은 응답을 받음. upstream reset, TLS mismatch, protocol mismatch, invalid header를 본다. |
| 503 | 일시적 과부하 또는 유지보수. `Retry-After`, autoscaling, connection pool, readiness 상태를 본다. |
| 504 | gateway/proxy가 upstream 응답을 제때 못 받음. upstream timeout, slow query, 네트워크 지연, timeout budget mismatch를 본다. |

## 헤더 운영 포인트

| Header | 핵심 | DevOps 적용 |
| --- | --- | --- |
| Date | 메시지 생성 시각 | UTC 기준 clock sync가 중요하다. NTP 문제는 캐시/로그 상관분석을 망친다. |
| Location | 새 리소스 또는 리다이렉트 대상 | 201, 3xx 응답에서 배포 도메인, scheme, path rewrite가 맞는지 확인한다. |
| Retry-After | 언제 다시 시도할지 | 503, 일부 3xx, 일시적 413에서 client/backoff 정책과 연결한다. |
| Vary | 캐시 키에 포함해야 할 요청 헤더 | gzip/br, 언어, User-Agent variant를 CDN이 잘 분리하는지 확인한다. |
| Accept-Encoding | 클라이언트가 받을 수 있는 압축 | gzip/br 설정, double compression, `Vary: Accept-Encoding` 누락을 확인한다. |
| Content-Type | payload 해석 방식 | API Gateway validation, 415, charset, JSON parser 오류와 연결된다. |
| Content-Encoding | 표현에 적용된 압축/encoding | upstream과 proxy의 압축 책임이 겹치면 장애가 난다. |
| Allow | 허용 method 목록 | 405 응답, CORS/OPTIONS, API Gateway method 정책 확인에 쓴다. |
| Server | origin server 제품 정보 | 상세 버전 노출을 줄인다. 보안 스캐너와 fingerprinting의 단서가 된다. |
| User-Agent | 호출자 제품 정보 | bot/SDK 식별에는 유용하지만 지나친 상세 정보와 개인정보성 값은 피한다. |

## Content Negotiation과 Vary

Content negotiation은 같은 URI라도 클라이언트 조건에 따라 다른 표현을 선택하는 구조다. 대표적으로 `Accept`, `Accept-Encoding`, `Accept-Language`가 있다.

운영에서 중요한 지점은 "응답이 무엇에 따라 달라졌는가"를 캐시가 알아야 한다는 점이다.

- gzip 응답과 plain 응답이 섞이면 `Vary: Accept-Encoding`을 확인한다.
- 언어별 페이지가 같은 URL에서 제공되면 `Vary: Accept-Language`가 필요할 수 있다.
- User-Agent 기반 응답 분기는 캐시 키 폭발과 fingerprinting 위험을 만든다.
- `Vary: *`는 프록시 캐시에 매우 불리하므로 원인을 찾아 줄이는 것이 좋다.

## 보안 고려사항

RFC 7231의 보안 절은 웹 애플리케이션 보안 전체를 다루지는 않지만, 인프라 담당자가 놓치기 쉬운 HTTP 계층 위험을 짚는다.

| 위험 | 운영 조치 |
| --- | --- |
| 파일/경로명 기반 공격 | path traversal, encoded slash, dot segment normalization을 WAF/Ingress/app에서 일관되게 처리한다. |
| command/code/query injection | 프록시 rewrite, header pass-through, query logging, backend parameter mapping을 점검한다. |
| 개인정보 노출 | access log의 query string, Referer, User-Agent, cookie 값을 마스킹한다. |
| URI 내 민감정보 | 토큰을 URL query/path에 싣지 않게 하고, 리다이렉트와 로그 저장소에서 유출 경로를 차단한다. |
| redirect fragment 노출 | Location 생성 시 fragment와 외부 redirect 정책을 검토한다. |
| 제품 정보 노출 | `Server`, detailed error page, framework banner를 줄인다. |
| fingerprinting | Accept-Language, User-Agent, Accept-Encoding 조합이 사용자를 식별할 수 있음을 고려한다. |

## DevOps 업무별 적용

### 1. 헬스 체크와 프로브

- `/livez`는 프로세스 생존, `/readyz`는 트래픽 수용 가능 여부로 분리한다.
- safe method인 GET/HEAD만 사용한다.
- 성공 기준은 200 또는 204처럼 명확한 2xx로 둔다.
- readiness가 실패해야 할 상황에는 503을 반환하고, 유지보수나 과부하가 예상되면 `Retry-After`를 검토한다.
- probe endpoint에는 캐시를 두지 않는다. `Cache-Control: no-store`를 명시하는 편이 안전하다.

### 2. 재시도 정책

- 기본 재시도 허용: GET, HEAD, OPTIONS, PUT, DELETE.
- 기본 재시도 금지: POST, PATCH, 결제/주문/로그인/메일 발송처럼 중복 부작용이 큰 요청.
- POST 재시도가 필요하면 idempotency key, request id, deduplication table이 있어야 한다.
- 503과 413의 일시 조건은 `Retry-After`를 존중한다.
- 502/504 재시도는 upstream이 실제로 요청을 처리했을 가능성을 고려해야 한다. timeout이 "실패"를 의미하지는 않는다.

### 3. Ingress/API Gateway 설정

- 허용 method를 명시하고 불허 method는 405와 `Allow`를 일관되게 반환한다.
- request body limit을 app, ingress, gateway에서 맞춘다. 불일치하면 413 원인 분석이 어려워진다.
- URI/header size limit을 문서화한다. 400/414가 어디서 생성됐는지 access log에 남긴다.
- upstream timeout, connect timeout, idle timeout을 서비스별 latency budget과 맞춘다.
- 502/503/504를 gateway가 만든 것인지 app이 만든 것인지 로그 필드로 분리한다.

### 4. CDN/캐시

- 캐시 대상은 기본적으로 GET/HEAD로 제한한다.
- 404, 410, 301 같은 기본 캐시 가능 응답은 의도한 TTL을 명시한다.
- 인증이 걸린 응답은 `Cache-Control`을 명확히 하고, 공유 캐시에 저장되지 않도록 한다.
- content negotiation이 있으면 `Vary`를 빠뜨리지 않는다.
- PUT/DELETE 이후 같은 URI의 캐시 무효화 전략을 배포 절차에 포함한다.

### 5. 장애 분석

장애 시 우선 분리할 축:

| 질문 | 확인할 데이터 |
| --- | --- |
| 상태 코드는 누가 만들었나? | app log, ingress access log, ALB target status, Envoy response flags |
| upstream까지 요청이 도달했나? | request id, trace id, upstream_status, target_processing_time |
| timeout인가 invalid response인가? | 504 vs 502, upstream reset, TLS/protocol log |
| 과부하인가 배포 중 drain인가? | 503 비율, readiness 변화, autoscaling event, connection pool |
| 캐시가 개입했나? | Age, X-Cache, cache_status, Vary, Cache-Control |
| 재시도가 중복 처리를 만들었나? | method, idempotency key, duplicate request id, DB unique violation |

## 서비스 설계 체크리스트

새 HTTP 서비스를 운영에 올리기 전에 아래 항목을 문서화한다.

- Method contract: endpoint별 허용 method, safe/idempotent 여부.
- Status contract: 성공/실패/비동기/검증 오류/과부하 코드.
- Retry contract: client, gateway, job runner가 재시도해도 되는 조건.
- Cache contract: 캐시 가능 여부, TTL, `Vary`, 인증 응답 처리.
- Header contract: `Content-Type`, `Location`, `Retry-After`, `Allow`, `Server` 정책.
- Limit contract: request body, URI length, header size, timeout.
- Observability contract: access log 필드, request id, upstream status, latency breakdown.
- Security contract: query masking, sensitive header redaction, TRACE/CONNECT 정책, error page 노출 수준.

## 실무 로그 필드 추천

프록시/Ingress/CDN access log에는 최소한 아래 필드를 남긴다.

```text
timestamp
request_id
method
scheme
host
path
status
upstream_status
bytes_sent
request_time
upstream_connect_time
upstream_header_time
upstream_response_time
user_agent
referer
cache_status
retry_attempt
route_name
upstream_name
```

민감정보가 들어갈 수 있는 query string, Authorization, Cookie, Set-Cookie, 일부 Referer는 저장 전 마스킹한다.

## 학습 순서

1. RFC 7231 전체를 한 번 훑되, ABNF와 IANA 표는 건너뛴다.
2. 4.2, 4.3, 6, 7.1, 9장을 집중해서 읽는다.
3. 현재 운영 중인 Ingress/API Gateway 설정과 대조한다.
4. 실제 장애 티켓에서 502/503/504, 400/413/415, 301/302/307 사례를 찾아 이 문서의 표에 매핑한다.
5. 새 서비스 템플릿이나 Runbook에 method/status/retry/cache 계약을 추가한다.

## 원문 링크

| 항목 | 링크 |
| --- | --- |
| RFC 7231 Datatracker | <https://datatracker.ietf.org/doc/html/rfc7231> |
| RFC 7231 텍스트 | <https://www.rfc-editor.org/rfc/rfc7231.txt> |
| RFC 9110 HTTP Semantics | <https://datatracker.ietf.org/doc/html/rfc9110> |
| RFC 7234 Caching | <https://datatracker.ietf.org/doc/html/rfc7234> |
| RFC 7235 Authentication | <https://datatracker.ietf.org/doc/html/rfc7235> |
