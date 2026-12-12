# 토스플레이스 고객지원 가이드 → LENS 원문 대조 현황
- 최종 대조 기준: 2026-12-07
- 목적: 공식 페이지를 연결하는 데 그치지 않고, 설치 상황·실제 버튼 순서·VAN 호환성·증상과 조치를 LENS에서 검색 가능하게 재구성한다.
- 설치 가이드 URL: https://guide.tossplace.com/install/
- **설치하기의 세부 문서 12개 모두 확인 및 LENS 검색 데이터 등록**
- 신규 설치 메뉴 트리 46개 + 문제 해결 11개 = 총 57개 등록.
- 단, 원문 이미지나 모든 문장을 복제하지 않으며, 화면 사진과 세부 UI 변경은 반드시 출처 링크에서 재확인한다.

## 설치하기: 12/12 문서 구조화
1. [토스 포스 사용 가능한 기기 및 사양](https://guide.tossplace.com/install/pos-requirements) — LENS 문서화·원문 출처 연결 완료
2. [기기 조합별 연결 케이블 알아보기](https://guide.tossplace.com/install/connect-overview) — LENS 문서화·원문 출처 연결 완료
3. [프론트·토스 포스 연결하기](https://guide.tossplace.com/install/front-pos) — LENS 문서화·원문 출처 연결 완료
4. [프론트·토스 포스·터미널 연결하기](https://guide.tossplace.com/install/front-pos-terminal) — LENS 문서화·원문 출처 연결 완료
5. [프론트·터미널 연결하기](https://guide.tossplace.com/install/front-terminal) — LENS 문서화·원문 출처 연결 완료
6. [프론트·CAT 단말기 연결하기](https://guide.tossplace.com/install/front-cat) — LENS 문서화·원문 출처 연결 완료
7. [프론트·타사 포스 연결하기](https://guide.tossplace.com/install/front-3rd-party-pos) — LENS 문서화·원문 출처 연결 완료
8. [프론트·포스에 터미널 추가](https://guide.tossplace.com/install/add-terminal) — LENS 문서화·원문 출처 연결 완료
9. [프론트·터미널에 포스 추가](https://guide.tossplace.com/install/add-pos) — LENS 문서화·원문 출처 연결 완료
10. [영수증 프린터 연결하기](https://guide.tossplace.com/install/receipt-printer) — LENS 문서화·원문 출처 연결 완료
11. [금전함 연결하기](https://guide.tossplace.com/install/cash-drawer) — LENS 문서화·원문 출처 연결 완료
12. [바코드 스캐너 연결하기](https://guide.tossplace.com/install/barcode-scanner) — LENS 문서화·원문 출처 연결 완료

## 이번 반영 자료
- `data/kpn-toss-install-hardware-navigation.md`: 사양·케이블·VAN별 모델 17개
- `data/kpn-toss-install-device-navigation.md`: 신규 연결 및 장비 추가 17개
- `data/kpn-toss-install-peripherals-navigation.md`: 프린터·금전함·바코드 12개
- `data/kpn-toss-install-verified-fix.md`: 설치 문제해결 11개
- `index.html`: 검색 결과를 설치 가이드 단위로 그룹화, 전체 단계 보기, 원본 링크 클릭, 검색 결과 공유 URL

## 전체 사이트 범위 관련 주의
`https://guide.tossplace.com/` 전체에는 설치하기 외에도 시작하기, 매장 운영하기, 여러 매장 관리하기, 비즈니스 앱, 문제 해결 영역이 있다.
기존 LENS에 토스 운영 안내 자료가 일부 등록되어 있지만 **이 다섯 영역을 전수 대조하거나 모두 등록했다고 볼 수 없음.**
앞으로 추가 자료를 검토할 때는 페이지별로 원문을 열어 확인하고 중복 경로를 합치며, 메뉴 이름과 지원 기종·버전을 별도로 기록한다.

## 품질 원칙
1. 가이드에서 정의한 실제 기기 화면 경로와 LENS 자체의 '설치하기' 분류 경로를 혼동하지 않는다.
2. 토스 포스의 인터넷 기반 주문 공유와 프론트·프린터의 내부 네트워크 요구사항을 구분한다.
3. 인증 번호, 고객 개인정보, 매장 계정 정보 등은 공개 저장소에 넣지 않는다.
4. 타사 포스의 토스 프론트 호환성은 공식 설치 문서에 명시된 예외를 우선한다.
5. 고객에게 보여줄 각 절차에 원문 출처를 제공하고, 확인되지 않은 버튼은 만들어 넣지 않는다.

## 2026-12-12 장비별 공식 가이드 추가 확인
- 설치: [공식 설치 목차](https://guide.tossplace.com/install/)의 세부 문서 12개를 기존 설치 색인과 대조했다.
- 설정·운영: 오더포스, 키오스크 단독 운영·접근성, 토스오더 테이블주문, 프론트 고객 화면을 `data/toss-official-device-guide.md`에 연결했다.
- 문제 해결: [공식 문제 해결 목차](https://guide.tossplace.com/trouble/)에서 기기 연결, 결제, 대리점 문의, 자주 묻는 질문의 범위를 확인했다. 하위 문서와 기존 LENS 항목의 전수 대조는 남아 있다.
