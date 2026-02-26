# 전자식 차일드락 시스템 

---

# 1. Use Case Diagram

[usecase_diagram.drawio](https://github.com/user-attachments/files/25467201/usecase_diagram.drawio)
<img width="1139" height="722" alt="Usecase Diagram drawio" src="https://github.com/user-attachments/assets/97813d67-0213-454e-bbf2-427d12318870" />


---

# 2. Use Case 상세 명세 및 Sequence Diagram



## UC-01: 도어 잠금/해제 제어

### Actor  
운전자

### 목적  
운전석에 위치한 차일드락 버튼을 통해 후석 좌/우 도어의 전자식 잠금 상태를 개별적으로 제어한다.

### 사전 조건  
- 차량 시동이 ON 또는 ACC 상태이다.  
- 전자식 차일드락 시스템이 정상 동작 중이다.

### 기본 흐름  
1. 운전자가 센터 콘솔의 차일드락 버튼을 누르고 좌/우 도어를 선택한다.  
2. 시스템이 버튼 입력 신호를 수신한다.  
3. 후측방 위험 감지 상태를 확인한다.  
4. 위험이 감지되지 않은 경우, 선택된 도어의 잠금 상태를 토글한다(잠금 ↔ 해제).  
5. 변경된 상태를 계기판(클러스터) 및 도어 LED를 통해 표시한다.

### 대안 흐름  
- 후측방 레이더 센서가 접근 물체를 감지한 경우, 해제 요청을 무시한다.  
- 경고음 및 경고등을 출력한다.  
- 해당 도어는 잠금 상태를 유지한다.

### 사후 조건  
- 선택된 도어의 잠금 상태가 변경된다.  
- 변경된 상태가 HMI에 반영된다.

### 예외 처리  
- 시스템 오류 발생 시 모든 도어 잠금을 해제한다.  
- 경고등을 점등하여 운전자에게 알린다.

### 위험 시나리오 기반 안전 설계

| UC | 위험 시나리오 | Failure Mode | 대응 방안 (Safety Design) |
|----|--------------|--------------|---------------------------|
| UC-01 | 상황 A (Sensor Fault) | 후측방 센서 오류 상태에서 해제 수행 | 센서 유효성 검사 및 오류 시 Unlock 금지, DTC 저장 |
| UC-01 | 상황 B (Actuator Failure) | HMI상 잠금 표시되나 실제 도어 해제 상태 | 액추에이터 피드백 확인 로직 추가, 상태 불일치 시 경고 |
| UC-01 | 상황 C (MCU Freeze) | 제어 ECU 멈춤으로 잠금 상태 비정상 전환 | Watchdog 적용, Reset 시 기본 상태 잠금 유지 |
---

### Sequence Diagram

[[UC-01] 도어 잠금_해제 제어.drawio](https://github.com/user-attachments/files/25467204/UC-01._.drawio)<br>
<img width="891" height="691" alt="UC-01  도어 잠금_해제 제어- Sequence Diagram drawio" src="https://github.com/user-attachments/assets/099d99b4-5043-4b9a-9c75-b30072eed0f9" />


---

## UC-02: 후측방 위험 감지 및 잠금 강제 유지

### Actor  
후측방 레이더 센서, 운전자

### 목적  
정차 또는 저속 주행 중 도어 개방 시도 시 후방 접근 물체를 감지하여 사고를 예방한다.

### 사전 조건  
- 차량 속도가 10km/h 이하이거나 정차 상태이다.  
- 차일드락이 활성화되어 있다.

### 기본 흐름  
1. 차량이 정차 또는 저속 상태에 진입한다.  
2. 후측방 레이더 센서가 주변을 지속적으로 스캔한다.  
3. 자전거, 오토바이 등 접근 물체가 감지되면 위험 신호를 발생시킨다.  
4. 해당 측 도어의 잠금 상태를 강제로 유지한다.  
5. 클러스터 경고 팝업, 경고음, 도어 핸들 LED 점멸을 출력한다.  
6. 위험 물체가 통과하면 시스템은 정상 모드로 복귀한다.

### 대안 흐름  
- 운전자가 강제 해제 버튼을 2초 이상 누를 경우,  
  잠금은 해제하되 경고 표시는 유지한다.

### 사후 조건  
- 위험 상황 해소 후 시스템이 정상 감시 모드로 복귀한다.

### 예외 처리  
- 레이더 오작동이 감지되면 경고등을 점등한다.  
- 시스템은 수동 제어 모드로 전환된다.

### 위험 시나리오 기반 안전 설계
| UC | 위험 시나리오 | Failure Mode | 대응 방안 |
|----|--------------|--------------|-----------|
| UC-02 | 접근 물체 미감지 | 위험 존재하나 감지 실패 | 레이더 신뢰도 검증 및 연속 감지 조건 적용 |
| UC-02 | 레이더 고장 | 오작동 상태에서 해제 | 센서 유효성 검사 및 DTC 저장 |
| UC-02 | 오감지 | 위험 없음에도 잠금 유지 | 지속 시간 조건 적용 |
---

### Sequence Diagram

[[UC-02] 후측방 위험 감지 및 잠금 강제 유지.drawio](https://github.com/user-attachments/files/25467218/UC-02.drawio)<br>
<img width="841" height="691" alt="UC-02  후측방 위험 감지 및 잠금 강제 유지- Sequence Diagram drawio" src="https://github.com/user-attachments/assets/6f5ede6d-6c05-4345-91cb-1148a7fa2364" />


---

## UC-03: 충돌 감지 시 긴급 전체 잠금 해제

### Actor  
충돌 감지 센서(에어백 ECU), 탑승자

### 목적  
사고 발생 시 전자식 잠금으로 인한 내부 고립을 방지하고 신속한 탈출을 지원한다.

### 사전 조건  
- 차량이 주행 중이거나 정차 상태이다.  
- 차일드락 활성 여부와 관계없이 동작한다.

### 기본 흐름  
1. 에어백 ECU 또는 충격 센서가 임계값 이상의 충격을 감지한다.  
2. 충격 신호가 차일드락 제어 모듈로 즉시 전달된다.  
3. 모든 도어의 전자식 잠금을 즉시 해제한다.  
4. 비상등을 자동 점등하고 경고음을 출력한다.  
5. 탑승자는 도어 레버를 조작하여 차량에서 탈출할 수 있다.

### 대안 흐름  
- 전자 시스템 전원이 완전히 차단된 경우,  
  물리적 2단계 강제 해제 레버를 통해 수동으로 도어를 개방한다.

### 사후 조건  
- 모든 도어는 잠금 해제 상태를 유지한다.  
- 차량 재시동 전까지 차일드락은 자동 재활성화되지 않는다.

### 예외 처리  
- 급제동 등으로 인한 오감지 발생 시,  
  운전자 확인 후 재잠금이 가능하다.

### 위험 시나리오 기반 안전 설계

| UC | 위험 시나리오 | Failure Mode | 대응 방안 |
|----|--------------|--------------|-----------|
| UC-03 | 충돌 후 Unlock 실패 | 내부 고립 발생 | 충돌 신호 최우선 처리 및 즉시 Unlock |
| UC-03 | 오감지 | 불필요 Unlock | 다중 센서 임계값 판단 적용 |

---

### Sequence Diagram
[[UC-03] 충돌 감지 시 긴급 전체 잠금 해제.drawio](https://github.com/user-attachments/files/25467221/UC-03.drawio)
<img width="901" height="691" alt="UC-03  충돌 감지 시 긴급 전체 잠금 해제 - Sequence Diagram drawio" src="https://github.com/user-attachments/assets/9c881579-150d-42c5-9765-dab415752e76" />


---

# 3. State Diagram 

[state_diagram.drawio](https://github.com/user-attachments/files/25467224/state_diagram.drawio)
<img width="1301" height="1051" alt="전자식 차일드락 시스템 - State Diagram  drawio" src="https://github.com/user-attachments/assets/dd09b0cd-8e47-485a-a687-91e4830587cd" />
