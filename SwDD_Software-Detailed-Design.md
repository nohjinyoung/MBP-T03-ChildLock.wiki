# SwDD: Software Detailed Design (소프트웨어 상세 설계서)

본 문서는 MBP-T03-ChildLock 시스템의 핵심 유스케이스(Use Case)별 내부 동작 논리와 알고리즘 흐름을 정의한 상세 설계서입니다.

## 목차 (Table of Contents)
1. [UC-01: 지능형 하차 보조 (Advanced SEA) Flow](#1-uc-01-지능형-하차-보조-advanced-sea-flow)
2. [UC-02: 생체 신호 연동 비상 대응 (Active Rescue) Flow](#2-uc-02-생체-신호-연동-비상-대응-active-rescue-flow)
3. [UC-04: 크래시 언락 (Crash Unlock) Flow](#3-uc-04-크래시-언락-crash-unlock-flow)
4. [UC-06: 하이브리드 제어 및 상태 시각화 Flow](#4-uc-06-하이브리드-제어-및-상태-시각화-flow)

---

## 1. UC-01: 지능형 하차 보조 (Advanced SEA) Flow
> **담당자**: 노진영
> **목적**: 하차 시 후측방 위험을 감지하여 도어 잠금을 강제로 유지하고 개문 사고를 예방하는 알고리즘.

<img width="522" height="991" alt="UC1_노진영" src="https://github.com/user-attachments/assets/b5e0f70d-0f85-4165-a75c-e435e73329f2" />

### ⚙️ 핵심 제어 로직 (Logic Steps)
1. **상태 확인**: 차일드락이 ON 상태인지 확인. (OFF일 경우 일반 해제 진행)
2. **트리거**: 운전자(또는 승객)의 도어 Unlock 버튼 입력 발생.
3. **센서 평가**: 
   - 후측방 레이더 센서 활성화 및 고장 여부 진단.
   - 센서 고장 시: **Safe State(잠금 유지)** 진입 및 계기판 경고 팝업 표출.
4. **위험 판단**: 후측방에서 고속으로 접근하는 물체(차량, 자전거 등) 스캔.
   - 위험 접근 시: 도어 잠금 상태 강제 유지 및 시각/청각적 경고 출력.
   - 안전 확보 시: 도어 잠금 정상 해제.

---

## 2. UC-02: 생체 신호 연동 비상 대응 (Active Rescue) Flow
> **담당자**: 이우진
> **목적**: 차량 내 방치된 영유아의 생체 이상 징후를 감지하고 능동적으로 구조 환경을 조성하는 알고리즘.

<img width="362" height="792" alt="UC2_이우진" src="https://github.com/user-attachments/assets/c50307b0-94aa-4ffd-ae49-d230832f7eec" />

### ⚙️ 핵심 제어 로직 (Logic Steps)
1. **선행 조건**: 차량 시동 OFF 및 운전자 이석 확인.
2. **모니터링**: ROA 센서(실내 승객 모니터링) 작동.
3. **위험 감지**: 탑승객의 고체온 또는 이상 호흡 징후 판단.
4. **구조 모드 실행 (다중 제어)**:
   - 환기를 위한 창문 일부 하강.
   - 주변 알림을 위한 비상등 점멸 및 경적 작동.
   - B필러 디스플레이에 외부 구조용 QR/NFC 활성화.
5. **구조자 인증**: 외부 구조자가 QR 스캔.
   - 인증 실패: 스캔 대기 상태 유지.
   - 인증 성공: 도어 잠금 강제 해제(Unlock) 및 구조 진행.

---

## 3. UC-04: 크래시 언락 (Crash Unlock) Flow
> **담당자**: 김정효
> **목적**: 사고 발생 시 차량 전원 상태와 무관하게 모든 도어의 잠금을 즉시 해제하여 골든타임을 확보하는 알고리즘.

<img width="751" height="1237" alt="UC4_김정효" src="https://github.com/user-attachments/assets/ee6ccff0-ba6f-4f43-ae4e-b764c41bbbda" />

### ⚙️ 핵심 제어 로직 (Logic Steps)
1. **사고 감지**: G-Sensor의 임계치 초과 충격 감지 또는 Airbag ECU의 전개 신호 발생.
2. **긴급 해제 판단**: 기존의 정상적인 도어락 제어 로직(Normal Logic)을 Bypass(우회).
3. **해제 명령 전송**: 전 도어 액추에이터에 강제 해제(Force Unlock) 명령 전달.
4. **전원 상태 분기 (Fail-Operational)**:
   - 배터리 정상: 전자식 해제 (Electronic Release).
   - 배터리 단선/방전: 기계적 해제 (Mechanical Release, ISO 26262 준수).
5. **상태 피드백**: 해제 완료 확인 후 계기판(Cluster)에 'Crash Unlock Active' 표출.

---

## 4. UC-06: 하이브리드 제어 및 상태 시각화 Flow
> **담당자**: 김가현
> **목적**: 운전자가 상황에 맞게 물리 버튼(일괄 제어)과 디스플레이(개별 제어)를 유연하게 선택하고 상태를 피드백 받는 알고리즘.

<img width="177" height="266" alt="UC6_김가현" src="https://github.com/user-attachments/assets/567e10c0-0359-4fc7-8637-e688cf76cada" />

### ⚙️ 핵심 제어 로직 (Logic Steps)
1. **입력 감지**: 운전자의 조작 인터페이스(운전석 마스터 버튼 vs 인포테인먼트 화면) 판별.
2. **조작 분기**:
   - **마스터 버튼 조작**: 양측 뒷좌석 도어 일괄 제어(Lock/Unlock).
   - **디스플레이 조작**: 좌측/우측 도어 중 특정 도어 선택적 제어.
3. **주행 상태 인터락 (Interlock)**: 차량 속도 및 기어 상태를 확인하여 주행 중 잘못된 해제 명령 차단.
4. **상태 동기화**: 제어 명령 수행 후, 물리 버튼의 LED 인디케이터와 계기판/HUD의 시각적 UI를 일치시킴.