# Hamsafar (ҳамсафар)

> **ҳамсафар** — Tajik for "fellow traveler"

A mobile web prototype that brings Tajikistan's offline shared-taxi stands online.

## Background & Problem

To get from Dushanbe (Душанбе) to destinations like Khorog (Хоруғ), you have to take a shared taxi, and booking one can only be done in person.

- You have to go to the taxi stand (автостансия) yourself **the day before** departure
- You have to find a driver, claim a seat, and haggle over the price
- Foreign tourists face a language barrier (Tajik/Russian), so information is harder to get and the risk of being overcharged is higher
- Departure times are flexible by local custom, and cars leave only once every seat is filled, so you often can't be sure when the car will actually set off

**Hamsafar's goal is to save you that day-before trip to the stand.** It also aims to make departures dependable, so travelers catching a flight or on a tight schedule aren't left with a ride that falls through or leaves late.

## Three Core Features

### 1. Booking information
- Departure stand: name + Google Maps link (e.g., Автостансияи Бадахшон)
- Driver: name, rating, number of trips, **phone number (tap to call)**
- Vehicle: model, year, license plate, air conditioning, luggage capacity
- Price: **set by seat position** (front 400 / middle 350 / back 300 somoni). Prices vary by car and driver, and they're fixed: the same price locals pay

### 2. Booking status
- Passengers: see how full each car is ("3 of 6 filled") and check open and taken seats on the seat map
- Drivers: live seat-fill status for each trip in the trip list (3/6 пур), alerts for new booking requests, and a total earnings summary once the car is full

### 3. Chat
- 1:1 chat between passenger and driver
- **Automatic translation** shown on every message (English ↔ Tajik), so language is no longer a barrier
- Call the driver directly from the chat screen

## Screens

### Passenger flow (English UI)

| Screen | Name | Description |
|------|------|------|
| P1 | Search | Search by origin/destination/date/passengers, fixed-price notice, popular routes |
| P2 | Results | List of cars: driver, vehicle, price, and seat-fill status |
| P3 | Choose your seat | Pick a seat on the seat map (priced by position), stand location map, call the driver |
| P4 | Ticket | Confirmed booking ticket: where, with whom, how much (pay cash on-site) |
| P5 | Chat | Chat with the driver (auto-translated) |

### Driver flow (Tajik UI + English captions)

| Screen | Name | Description |
|------|------|------|
| D0 | Ронанда (Driver) Home | Choose between creating a ride and checking booking status |
| D1 | Масири нав (New route) | **Create a ride**: route, date (chips + calendar), number of seats, vehicle details (A/C, year, luggage), per-seat pricing |
| D2 | Сафарҳои ман (My trips) | **Booking status list**: active and completed trips, seat-fill status, new-request badges |
| D3 | Дархостҳо (Requests) | **Review booking requests**: seat map + accept or decline passenger requests |
| D4 | Chat | Chat with passengers (auto-translated) |
| D5 | Мошин пур шуд (Car is full) | Car full: earnings summary, passenger list, start the trip |

## Language Policy

- Place names are always written as **Tajik (English)**: Душанбе (Dushanbe), Хоруғ (Khorog)
- The passenger UI is in English; the driver UI is in Tajik with English captions
- Chat assumes automatic translation (mock data in this prototype)

## Getting Started

```bash
npm install
npm run dev      # Dev server (http://localhost:5173)
npm run build    # Production build
npm run lint     # ESLint
```

The layout is mobile-first (max width 430px), so it's best viewed in your browser's DevTools mobile view or on a real phone.

## Tech Stack

- React 19 + TypeScript
- Vite
- Plain CSS (design tokens as CSS variables, no UI libraries)

## Project Structure

```
src/
├── App.tsx                     # App shell: role select → passenger or driver flow
├── App.css                     # All styles (design tokens live in index.css)
├── index.css                   # Reset + CSS variables (color palette)
├── data.ts                     # Shared types & constants (city names, seat prices, mock data)
│
├── components/                 # Shared components
│   ├── RoleSelect.tsx          # Landing: choose passenger or driver role
│   ├── ChatScreen.tsx          # Chat screen (shared by both roles, auto-translated bubbles)
│   ├── Calendar.tsx            # Monthly calendar date picker (Tajik labels)
│   ├── Dots.tsx                # Seat-fill dot indicator
│   ├── CheckBadge.tsx          # Confirmed/completed check icon
│   ├── PhoneIcon.tsx           # Phone icon
│   └── Mountains.tsx           # Decorative Pamir mountains background
│
├── passenger/                  # Passenger flow
│   ├── PassengerFlow.tsx       # Screen navigation + state management
│   ├── SearchScreen.tsx        # P1 Search
│   ├── ResultsScreen.tsx       # P2 Car list
│   ├── SeatSelectScreen.tsx    # P3 Seat selection
│   └── TicketScreen.tsx        # P4 Ticket
│
└── driver/                     # Driver flow
    ├── DriverFlow.tsx          # Screen navigation + state management (prices → earnings)
    ├── DriverHome.tsx          # D0 Driver home
    ├── AddRouteScreen.tsx      # D1 Create a ride
    ├── RoutesListScreen.tsx    # D2 Booking status list
    ├── RequestsScreen.tsx      # D3 Review booking requests
    └── CarFullScreen.tsx       # D5 Car full
```

## Prototype Notes

- All data is mocked (hard-coded); there is no backend or database (`src/data.ts`)
- Payment is assumed to be **cash on-site**, not online, following local practice
- Per-seat prices the driver sets in D1 update live in the D2 seat map, the D3 request cards, and the D5 earnings calculation
- Call buttons are `tel:` links, so on a real mobile device they open the phone app
- Design mockups: based on `hamsafar_passenger_flow.svg` and `hamsafar_driver_flow.svg`

---

# Hamsafar (ҳамсафар)

> **ҳамсафар** — 타직어로 "여행의 동반자(fellow traveler)"

타지키스탄의 오프라인 합승 택시(share taxi) 승강장을 온라인으로 옮긴 모바일 웹 서비스 프로토타입입니다.

## 배경 · 문제

두샨베(Душанбе)에서 호루그(Хоруғ) 같은 관광지로 가려면 합승 택시를 타야 하는데, 예약 방법이 전부 오프라인입니다.

- 출발 **하루 전날** 택시 승강장(автостансия)에 직접 찾아가야 함
- 기사님을 직접 컨택해서 자리를 잡고, 가격을 흥정해야 함
- 외국인 관광객은 언어 장벽(타직어/러시아어) 때문에 정보 접근이 더 어렵고 바가지 위험이 있음
- 현지 관습상 출발 시간이 유동적이고, 좌석이 다 차야 출발하므로 차가 실제로 언제 출발할지 확신하기 어려움

**Hamsafar는 전날 승강장에 가는 수고를 없애는 것이 목표입니다.** 또한 출발 시간을 믿을 수 있게 만들어, 공항에 가야 하거나 일정이 급한 여행자가 약속 파기나 지연을 겪지 않도록 하는 것을 기대합니다.

## 핵심 기능 3가지

### 1. 예약 정보 제공
- 출발 승강장 정보: 이름 + Google Maps 링크 (예: Автостансияи Бадахшон)
- 기사 정보: 이름, 평점, 운행 횟수, **전화번호 (탭하면 바로 통화)**
- 차량 정보: 차종, 연식, 번호판, 에어컨 여부, 짐 적재 개수
- 가격: **좌석 위치별 가격** (앞 400 / 중간 350 / 뒤 300 сомонӣ) — 차량·기사에 따라 다름, 현지인과 동일한 정찰제

### 2. 예약 현황
- 승객: 차량별 좌석 충원 현황("3 of 6 filled"), 좌석맵에서 빈자리/선점된 자리 확인
- 기사: 운행 리스트에서 실시간 충원 현황(3/6 пур), 새 예약 요청 알림, 만차 시 총수익 요약

### 3. 채팅
- 승객 ↔ 기사 1:1 채팅
- 메시지마다 **자동 번역** 표시 (영어 ↔ 타직어) — 언어 장벽 해소
- 채팅 화면에서 바로 전화 연결 가능

## 화면 구성

### 승객 플로우 (영어 UI)

| 화면 | 이름 | 설명 |
|------|------|------|
| P1 | Search | 출발/도착/날짜/인원 검색, 가격 정찰제 안내, 인기 노선 |
| P2 | Results | 차량 목록 — 기사·차량·가격·좌석 충원 현황 |
| P3 | Choose your seat | 좌석맵에서 자리 선택(위치별 가격), 승강장 지도, 기사 통화 |
| P4 | Ticket | 예약 확정 티켓 — 어디서/누구와/얼마 (현장 현금 결제) |
| P5 | Chat | 기사와 채팅 (자동 번역) |

### 기사 플로우 (타직어 UI + 영어 캡션)

| 화면 | 이름 | 설명 |
|------|------|------|
| D0 | Ронанда 홈 | 예약 생성 / 예약 현황 중 선택 |
| D1 | Масири нав | **예약 생성** — 노선, 날짜(칩 + 캘린더), 좌석 수, 차량 정보(에어컨·연식·짐), 좌석별 가격 설정 |
| D2 | Сафарҳои ман | **예약 현황 리스트** — 진행 중/완료된 운행, 충원 현황, 새 요청 배지 |
| D3 | Дархостҳо | **예약 수락 확인** — 좌석맵 + 승객 요청 수락/거절 |
| D4 | Chat | 승객과 채팅 (자동 번역) |
| D5 | Мошин пур шуд | 만차 완료 — 수익 요약, 동승자 목록, 운행 시작 |

## 언어 정책

- 지명은 항상 **타직어 (영어)** 병기: Душанбе (Dushanbe), Хоруғ (Khorog)
- 승객 UI는 영어, 기사 UI는 타직어 + 영어 캡션
- 채팅은 자동 번역 전제 (프로토타입에서는 목업 데이터)

## 실행 방법

```bash
npm install
npm run dev      # 개발 서버 (http://localhost:5173)
npm run build    # 프로덕션 빌드
npm run lint     # ESLint
```

모바일 우선 레이아웃(최대 430px)이므로 브라우저 개발자 도구의 모바일 뷰나 실제 폰에서 보는 것을 권장합니다.

## 기술 스택

- React 19 + TypeScript
- Vite
- 순수 CSS (CSS 변수 기반 디자인 토큰, 라이브러리 없음)

## 프로젝트 구조

```
src/
├── App.tsx                     # 앱 셸: 역할 선택 → 승객/기사 플로우 분기
├── App.css                     # 전체 스타일 (디자인 토큰: App.css 상단 index.css 참고)
├── index.css                   # 리셋 + CSS 변수(색상 팔레트)
├── data.ts                     # 공용 타입·상수 (도시명, 좌석 가격, 목업 데이터)
│
├── components/                 # 공용 컴포넌트
│   ├── RoleSelect.tsx          # 랜딩 — 승객/기사 역할 선택
│   ├── ChatScreen.tsx          # 채팅 화면 (승객·기사 공용, 자동 번역 말풍선)
│   ├── Calendar.tsx            # 월 캘린더 날짜 선택 (타직어 라벨)
│   ├── Dots.tsx                # 좌석 충원 점 표시
│   ├── CheckBadge.tsx          # 확정/완료 체크 아이콘
│   ├── PhoneIcon.tsx           # 전화 아이콘
│   └── Mountains.tsx           # 파미르 산맥 장식 배경
│
├── passenger/                  # 승객 플로우
│   ├── PassengerFlow.tsx       # 화면 전환 + 상태 관리
│   ├── SearchScreen.tsx        # P1 검색
│   ├── ResultsScreen.tsx       # P2 차량 목록
│   ├── SeatSelectScreen.tsx    # P3 좌석 선택
│   └── TicketScreen.tsx        # P4 티켓
│
└── driver/                     # 기사 플로우
    ├── DriverFlow.tsx          # 화면 전환 + 상태 관리 (가격→수익 연동)
    ├── DriverHome.tsx          # D0 기사 홈
    ├── AddRouteScreen.tsx      # D1 예약 생성
    ├── RoutesListScreen.tsx    # D2 예약 현황 리스트
    ├── RequestsScreen.tsx      # D3 예약 수락 확인
    └── CarFullScreen.tsx       # D5 만차 완료
```

## 프로토타입 참고사항

- 모든 데이터는 목업(하드코딩)입니다 — 백엔드/DB 없음 (`src/data.ts`)
- 결제는 온라인이 아니라 **현장 현금 결제** 전제 (현지 관행 반영)
- 기사 D1에서 설정한 좌석별 가격은 D2 좌석맵, D3 요청 카드, D5 수익 계산에 실시간 반영됩니다
- 전화 버튼은 `tel:` 링크라 실제 모바일 기기에서 전화 앱이 열립니다
- 디자인 목업: `hamsafar_passenger_flow.svg`, `hamsafar_driver_flow.svg` 기반
