# UseCase 다이어그램
<img width="550" height="700" alt="차일드락 drawio" src="https://github.com/user-attachments/assets/5104b2b6-8cbd-4206-a63b-e1c026201f84" />

## 목차 (Table of Contents)
1. [UC-01: 지능형 하차 보조 (Advanced SEA)](#uc-01-지능형-하차-보조-advanced-sea)
2. [UC-02: 생체 신호 연동 비상 대응 (Active Rescue)](#uc-02-생체-신호-연동-비상-대응-active-rescue)
3. [UC-03: 승객 구분형 스마트 잠금 (Smart Lock)](#uc-03-승객-구분형-스마트-잠금-smart-lock)
4. [UC-04: 크래시 언락 (Crash Unlock)](#uc-04-크래시-언락-crash-unlock)
5. [UC-05: 세이프티 리버싱 (Anti-Pinch)](#uc-05-세이프티-리버싱-anti-pinch)
6. [UC-06: 하이브리드 제어 및 상태 시각화 (Hybrid Control & Visibility)](#uc-06-하이브리드-제어-및-상태-시각화-hybrid-control--visibility)
7. [UC-07: 위치 기반 자동 해제 (Geo-Fencing Unlock)](#uc-07-위치-기반-자동-해제-geo-fencing-unlock)
8. [UC-08: 실내 조작 감지 및 알림 (Internal Attempt Alert)](#uc-08-실내-조작-감지-및-알림-internal-attempt-alert)

## UC-01: 지능형 하차 보조 (Advanced SEA)
> **관련 요구사항:** `REQ-01`

### 개요
하차 시 후측방에서 차량이나 이륜차가 접근할 경우, 운전자가 해제를 시도하더라도 시스템이 잠금을 유지하여 개문 사고를 예방함.

### 선행 조건
* 차일드 락 기능이 **활성화(ON)** 상태여야 함.

### 기본 흐름 (Basic Flow)
1. 운전자가 도어 잠금 해제 버튼을 누른다.
2. 시스템은 후측방 레이더 센서를 활성화하여 접근 물체를 스캔한다.
3. 접근 물체가 감지되지 않음이 확인되면 잠금을 정상 해제한다.

### 대안 흐름 (Alternative Flow - 위험 감지)
1. 운전자가 도어 잠금 해제 버튼을 누른다.
2. 시스템이 후측방에서 고속으로 접근하는 물체(차량/이륜차)를 감지한다.
3. 시스템은 도어의 물리적 잠금 상태를 **강제로 유지**한다(해제 불가).
4. 클러스터(계기판)에 경고 팝업을 표시하고, 청각적 경고음을 출력한다.

```mermaid
sequenceDiagram
    autonumber
    actor Driver as 운전자
    participant Button as 도어 해제 버튼
    participant ECU as 제어 유닛(i-ECLS)
    participant Radar as 후측방 레이더
    participant Lock as 도어 락 액추에이터
    participant Cluster as 계기판/알림

    Note over Driver, Cluster: 선행 조건: 차일드 락 ON 상태

    Driver->>Button: 잠금 해제 버튼 누름
    Button->>ECU: 해제 요청 신호
    ECU->>Radar: 후측방 스캔 활성화
    
    alt 위험 감지 (고속 접근체)
        Radar-->>ECU: [위험] 접근 물체 감지 (Danger)
        ECU->>Lock: 잠금 상태 강제 유지 (Keep Locked)
        ECU->>Cluster: 경고 팝업 및 경고음 출력
    else 안전 확인
        Radar-->>ECU: 감지된 물체 없음 (Safe)
        ECU->>Lock: 잠금 정상 해제 (Unlock)
    end
```

---

## UC-02: 생체 신호 연동 비상 대응 (Active Rescue)
> **관련 요구사항:** `REQ-08`, `REQ-09`, `NFR-03`

### 개요
차량 내 방치된 아동의 위험 상태(고체온, 질식 등)를 감지하여 능동적으로 구조 모드를 실행함.

### 선행 조건
* 차량 시동이 꺼지고(OFF), 운전자가 차량을 이석한 상태.

### 기본 흐름 (Basic Flow)
1. ROA(후석 승객 알림) 센서가 차량 내 잔류 승객을 지속 모니터링한다.
2. 승객의 체온이 임계치 이상 상승하거나 이상 호흡 패턴이 감지된다.
3. 시스템은 즉시 창문을 일부 개방하여 **환기(Ventilation)**를 수행한다.
4. 비상등을 점멸하고 경적을 울려 외부에 위험을 알린다.
5. B필러 디스플레이에 외부 구조자가 접근 가능한 **'구조용 QR/NFC'**를 활성화한다.
6. 외부 구조자가 QR을 스캔하여 도어 잠금을 해제하고 문을 연다.

```mermaid
sequenceDiagram
    autonumber
    participant ROA as ROA 센서
    participant ECU as 제어 유닛
    participant Window as 윈도우 모터
    participant Alert as 비상등/경적
    participant BPillar as B필러 디스플레이
    actor Rescuer as 외부 구조자
    participant Lock as 도어 락

    Note over ROA, Lock: 선행 조건: 시동 OFF, 운전자 이석

    loop 승객 모니터링
        ROA->>ECU: 실내 상태 데이터 전송
    end

    ROA->>ECU: [위험] 고체온/이상 호흡 감지
    
    par 능동적 구조 모드 실행
        ECU->>Window: 창문 일부 개방 (Ventilation)
        ECU->>Alert: 비상등 점멸 및 경적 (Alarm)
        ECU->>BPillar: 구조용 QR/NFC 활성화
    end

    Rescuer->>BPillar: QR 코드 스캔 (Scan)
    BPillar->>ECU: 인증 확인
    ECU->>Lock: 도어 잠금 해제 (Unlock)
    Rescuer->>Lock: 도어 개방 및 구조
```

---

## UC-03: 승객 구분형 스마트 잠금 (Smart Lock)
> **관련 요구사항:** `REQ-06`, `REQ-11`

### 개요
탑승객이 어린이나 카시트인 경우에만 지능적으로 차일드 락을 활성화하여 편의성과 안전을 동시에 확보함.

### 선행 조건
* 차량 시동이 켜진 상태(ON).

### 기본 흐름 (Basic Flow)
1. 승객이 뒷좌석에 탑승하거나 카시트가 장착된다.
2. 시트 무게 센서와 실내 카메라(In-cabin Cam)가 승객의 유형을 분석한다.
3. 분석 결과에 따라 시스템은 다음과 같이 동작한다:
    * **(조건 A - 성인):** 성인으로 판단될 경우, 차일드 락을 **비활성화(OFF)** 상태로 유지한다.
    * **(조건 B - 어린이):** 어린이로 판단될 경우, 차일드 락을 즉시 **자동으로 활성화(ON)**한다.
    * **(조건 C - ISOFIX 감지):** 시동 시 ISOFIX 체결이 확인될 경우, 계기판에 차일드 락 활성화 제안 팝업을 띄운다.

```mermaid
sequenceDiagram
    autonumber
    actor Passenger as 승객
    participant Sensor as 무게/카메라 센서
    participant ISOFIX as ISOFIX 센서
    participant ECU as 제어 유닛
    participant Lock as 도어 락
    participant Cluster as 계기판

    Passenger->>Sensor: 뒷좌석 탑승
    Sensor->>ECU: 승객 유형 분석 데이터 전송

    alt 조건 A: 성인 (Adult)
        ECU->>Lock: 차일드 락 OFF 유지
    else 조건 B: 어린이 (Child)
        ECU->>Lock: 차일드 락 자동 활성화 (Auto Lock)
        Lock-->>ECU: 잠금 완료
    else 조건 C: ISOFIX 감지 (시동 시)
        ISOFIX->>ECU: 체결 신호 감지
        ECU->>Cluster: "차일드 락 활성화 제안" 팝업 표시
    end
```

---

## UC-04: 크래시 언락 (Crash Unlock)
> **관련 요구사항:** `REQ-02`

### 개요
충돌 사고 발생 시 신속한 구조와 탈출을 위해 모든 도어의 잠금을 즉시 해제함.

### 선행 조건
* 차량 주행 중 또는 정차 중 **사고 발생 상황(Accident Occurring)**.

### 기본 흐름 (Basic Flow)
1. 차량의 충돌 센서(G-sensor)가 충격을 감지하거나 에어백이 전개된다.
2. 시스템은 배터리 전원 상태와 관계없이 **기계적으로 모든 도어의 잠금 장치를 해제(Unlock)**한다.
3. 외부 및 내부에서 즉시 문을 열 수 있는 상태로 전환된다.

```mermaid
sequenceDiagram
    autonumber
    participant Crash as 충돌/사고 발생
    participant GSensor as G-센서/에어백
    participant ECU as 제어 유닛
    participant Lock as 도어 락

    Crash->>GSensor: 충격 감지 (Impact)
    GSensor->>ECU: 크래시 신호 (Emergency Signal)
    
    Note right of ECU: 배터리 전원 무관 동작
    
    ECU->>Lock: [즉시] 모든 도어 잠금 해제 (Force Unlock)
    Lock-->>ECU: 해제 완료 (Open Ready)
```
---

## UC-05: 세이프티 리버싱 (Anti-Pinch)
> **관련 요구사항:** `REQ-03`

### 개요
차일드 락 작동 중 창문을 닫을 때 신체 끼임이 감지되면 즉시 개방하여 부상을 방지함.

### 선행 조건
* 뒷좌석 창문이 닫히는 동작 중(Closing).

### 기본 흐름 (Basic Flow)
1. 승객(어린이)의 신체가 창문에 닿아 윈도우 모터에 부하가 감지된다.
2. 시스템은 즉시 모터를 **역회전(Reverse)**시킨다.
3. 창문이 다시 **완전히 개방(Full Open)** 위치로 이동한다.

```mermaid
sequenceDiagram
    autonumber
    actor Child as 승객(어린이)
    participant Window as 윈도우 모터
    participant ECU as 제어 유닛

    Note over Child, ECU: 선행 조건: 창문 닫힘 동작 중

    Child->>Window: 신체 끼임 발생 (Obstruction)
    Window->>ECU: 모터 부하 전류 감지 (Load Detect)
    
    ECU->>Window: [즉시] 모터 역회전 (Reverse)
    Window->>Window: 완전 개방 위치로 이동 (Full Open)
```

---

## UC-06: 하이브리드 제어 및 상태 시각화 (Hybrid Control & Visibility)
> **관련 요구사항:** `REQ-04`, `REQ-05`

### 개요
운전자가 물리 버튼 또는 인포테인먼트 화면을 통해 유연하게 잠금을 제어하고, 직관적으로 상태를 확인함.

### 선행 조건
* 시스템 전원 ON 상태.

### 기본 흐름 (Master Control - 물리 버튼)
1. 운전자가 운전석 도어 암레스트의 **물리 버튼(Master Key)**을 누른다.
2. 전체 좌석의 차일드 락이 일괄 잠금 또는 해제된다.
3. 계기판(Cluster), HUD, 도어 버튼 LED에 현재 상태(ON/OFF) 아이콘이 동기화되어 표시된다.

### 대안 흐름 (Detail Control - 인포테인먼트)
1. 운전자가 인포테인먼트 화면의 차량 설정 메뉴에 진입한다.
2. 좌측 또는 우측 도어를 각각 **개별 선택**하여 잠금을 설정한다.
3. 선택된 도어만 잠금 상태로 전환되며, 해당 상태가 LED 및 화면에 점등된다.

```mermaid
sequenceDiagram
    autonumber
    actor Driver as 운전자
    participant PhyBtn as 물리 버튼(Master)
    participant AVN as 인포테인먼트(Detail)
    participant ECU as 제어 유닛
    participant Lock as 도어 락
    participant Display as 계기판/LED

    alt Master Control (물리 버튼)
        Driver->>PhyBtn: 버튼 누름
        PhyBtn->>ECU: 전체 제어 신호
        ECU->>Lock: 전 좌석 일괄 잠금/해제
        ECU->>Display: 상태 아이콘 동기화 (Sync)
    else Detail Control (인포테인먼트)
        Driver->>AVN: 좌/우 개별 도어 선택
        AVN->>ECU: 개별 제어 신호
        ECU->>Lock: 선택된 도어만 잠금
        ECU->>Display: 해당 도어 LED 점등
    end
```

---

## UC-07: 위치 기반 자동 해제 (Geo-Fencing Unlock)
> **관련 요구사항:** `REQ-07`

### 개요
사전에 등록된 안전 구역(집, 학교 등)에 도착하면 별도의 조작 없이 잠금을 자동으로 해제하여 편의성을 제공함.

### 선행 조건
* 차일드 락이 활성화된 상태로 주행 후 정차.

### 기본 흐름 (Basic Flow)
1. GPS 시스템이 현재 위치가 사용자가 등록한 **안전 구역(Safe Zone)** 내부임을 인식한다.
2. 운전자가 변속 기어를 **'P'(주차)** 단으로 변경한다.
3. 시스템은 즉시 모든 도어의 차일드 락을 자동으로 해제한다.

### 예외 흐름 (Exception Flow)
* 안전 구역 내에 위치하더라도 기어가 'P'단이 아닌 경우(예: N단 정차, D단 정차 등), 안전을 위해 잠금 상태를 유지한다.

```mermaid
sequenceDiagram
    autonumber
    participant GPS as GPS 모듈
    participant Gear as 변속기(GearBox)
    participant ECU as 제어 유닛
    participant Lock as 도어 락

    loop 주행 중 위치 확인
        GPS->>ECU: 현재 좌표 데이터
    end

    GPS->>ECU: [조건1] 안전 구역(Safe Zone) 진입 확인
    
    Gear->>ECU: [조건2] 기어 'P'단 변속 신호
    
    alt 조건 충족 (Safe Zone + P단)
        ECU->>Lock: 차일드 락 자동 해제 (Auto Unlock)
    else 예외 (기어 D/N단 등)
        ECU->>Lock: 잠금 상태 유지 (Keep Locked)
    end
```

---

## UC-08: 실내 조작 감지 및 알림 (Internal Attempt Alert)
> **관련 요구사항:** `REQ-10`

### 개요
잠금 상태에서 어린이가 문이나 창문을 열려고 시도할 경우, 이를 감지하여 운전자에게 상황을 알림.

### 선행 조건
* 차일드 락 활성화(ON) 상태.

### 기본 흐름 (Basic Flow)
1. 뒷좌석의 어린이가 도어 핸들을 당기거나 창문 버튼을 조작한다.
2. 물리적/전자적 잠금 상태이므로 문이나 창문은 반응하지 않는다.
3. 시스템은 조작 신호를 감지하여 즉시 계기판(Cluster)에 **"뒷좌석 문 열림 시도 감지"** 경고 문구를 띄운다.
4. 운전자는 뒤를 돌아보지 않고도 전방 주시 상태에서 상황을 인지한다.

```mermaid
sequenceDiagram
    autonumber
    actor Child as 승객(어린이)
    participant Handle as 도어/창문 조작부
    participant ECU as 제어 유닛
    participant Lock as 도어 락
    participant Cluster as 계기판

    Note over Child, Cluster: 선행 조건: 차일드 락 ON 상태

    Child->>Handle: 도어 핸들 당김 / 버튼 조작
    Handle->>ECU: 조작 시도 신호 입력
    
    ECU->>Lock: 동작 없음 (Ignore Action)
    
    ECU->>Cluster: "뒷좌석 문 열림 시도 감지" 경고 출력
    Note right of Cluster: 운전자 상황 인지
```

---

# State Diagram
```mermaid
stateDiagram-v2
    [*] --> Standby : 시동 ON

    state Standby {
        [*] --> Analyzing : 승객 탑승
        Analyzing --> Adult_Mode : 성인 감지
        Analyzing --> Child_Lock_Active : 어린이 감지 (REQ-06) 
    }

    state Child_Lock_Active {
        [*] --> Locked
        Locked --> Hazard_Detected : 해제 시도 + 후측방 위험 (REQ-01) 
        Hazard_Detected --> Locked : 위험 해소
        Locked --> Unlocked : 안전 구역 도착 (REQ-07) 
    }

    state Emergency_Mode {
        Note: 시동 OFF 후 발생
        [*] --> Sensing : 운전자 이석
        Sensing --> Rescue_Action : 고체온 감지 (REQ-08) 
        Rescue_Action --> Rescued : 외부인 QR 해제 (REQ-09) 
    }

    state Crash_Override {
         [*] --> Force_Unlock : 충돌 센서 감지 (REQ-02) 
    }

    Standby --> Emergency_Mode : 시동 OFF
    Child_Lock_Active --> Emergency_Mode : 시동 OFF
    
    %% 어떤 상태에서든 충돌 발생 시
    Standby --> Crash_Override : 충돌 발생
    Child_Lock_Active --> Crash_Override : 충돌 발생
    Emergency_Mode --> Crash_Override : 충돌 발생
```
