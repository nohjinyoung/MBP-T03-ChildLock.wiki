<html>
<body>

<!--StartFragment--><html><head></head><body>
UC (유스케이스) | 위험 시나리오 | Failure Mode (고장 모드) | 고장 유형 | 대응 방안 (Safety Design) | 안전 메커니즘 | 인터락 적용 여부
-- | -- | -- | -- | -- | -- | --
UC-01: 지능형 하차 보조 (Advanced SEA) | 상황 A (주행 중 버튼 조작) | 주행 중(3km/h 이상) 실수로 버튼이 눌려 도어 잠금이 해제됨 | Unintended Operation | 속도 센서(3km/h 초과) 및 기어 상태(D/R) 체크하여 주행 중 해제 명령 무시 | 인터락 로직 | FALSE
UC-01: 지능형 하차 보조 (Advanced SEA) | 상황 B (자전거 접근) | 후측방 센서 고장/지연으로 자전거 접근을 인식 못하고 문이 열림 | Loss of Function | 센서 주기적 진단(Diagnostic). 고장 감지 시 '잠금 유지(Safe State)' 진입 및 클러스터 경고 표출 | Safe State/진단 | FALSE
UC-01: 지능형 하차 보조 (Advanced SEA) | 상황 C (전원 상실) | 제어기 전원 상실 시 도어 락 액추에이터 제어 불가로 잠금이 풀림 | Unintended Release | 전원 차단 시 현재의 잠금(Lock) 상태를 물리적으로 유지하는 기계적 락(Bistable 릴레이) 적용 | 물리적 락 | FALSE
UC-02: 생체신호 연동 비상대응 (Active Rescue) | 상황 A (주행 중 버튼 조작) | 주행 중 센서 오작동/버튼 조작으로 비상 구조 모드(창문 개방 등)가 작동함 | Unintended Operation | 시동 OFF 및 도어 잠금 상태, 기어 P단에서만 구조 모드가 활성화되도록 조건 엄격화 | 조건부 활성화 | FALSE
UC-02: 생체신호 연동 비상대응 (Active Rescue) | 상황 B (자전거 접근) | 아이 구출을 위해 창문이 열리거나 외부에서 문을 열 때 자전거와 충돌 | Hazard Exposure | 비상 문 개방/창문 하강 전, 비상등 점멸 및 경적 작동을 선행하여 주변 자전거/차량에 강력 경고 | 사전 경고 | FALSE
UC-02: 생체신호 연동 비상대응 (Active Rescue) | 상황 C (전원 상실) | 차량 메인 배터 방전 시 비상 환기(창문 개방) 및 구조 알림 불가 | Loss of Function | 비상 대응 제어기 및 통신 모듈용 소형 백업 배터리 설계 반영 | 백업 전원 | FALSE
UC-03: 승객 구분형 스마트 잠금 (Smart Lock) | 상황 A (주행 중 버튼 조작) | 착좌 센서가 성인으로 오인식한 상태에서 주행 중 해제 버튼 조작 시 문 열림 | Unintended Operation | 탑승자 구분과 무관하게 주행 중(3km/h 이상)에는 물리적 도어 해제 절대 불가 로직 적용 | 인터락 로직 | FALSE
UC-03: 승객 구분형 스마트 잠금 (Smart Lock) | 상황 B (자전거 접근) | 성인 탑승자로 인식되어 차일드락이 해제되었으나 하차 시 자전거 접근 | Hazard Exposure | 스마트 잠금(성인)으로 해제되더라도, 도어 개방 시점에 UC-01(SEA) 모듈이 개입하여 일시 잠금 제어 | 모듈 간 연동 | FALSE
UC-03: 승객 구분형 스마트 잠금 (Smart Lock) | 상황 C (전원 상실) | 카메라/압력 센서 전원 상실 시 탑승자 판별 불가 | Loss of Function | 센서 에러 및 전원 상실 시 가장 안전한 상태인 '차일드락 활성화(Lock)' 상태를 디폴트로 유지 | Fail-Safe/Safe State | FALSE
UC-04: 크래시 언락 (Crash Unlock) | 상황 A (주행 중 버튼 조작) | 충돌 센서 노이즈로 인해 주행 중 크래시 언락이 오작동하여 문이 강제 개방됨 | Unintended Operation | 에어백 전개 신호 및 복수의 가속도 센서 신호가 AND 조건으로 충족될 때만 크래시 언락 수행 | 조건 강화 | FALSE
UC-04: 크래시 언락 (Crash Unlock) | 상황 B (자전거 접근) | 사고 발생 후 크래시 언락으로 문을 열고 탈출하려는데 후방에서 2차량/자전거 접근 | Hazard Exposure | 인명 구조(탈출)가 최우선이므로 언락은 보장하되, 도어 열림 시 최대 광량의 비상등/실내등 점멸로 외부 경고 | 외부 경고 | FALSE
UC-04: 크래시 언락 (Crash Unlock) | 상황 C (전원 상실) | 충돌 충격으로 메인 전원 및 통신 라인 완전 단선 | Loss of Function | 에어백 제어기(ACU) 내 커패시터(예비 전원)를 활용하여 도어록으로 직접 하드와이어링(Hard-wired) 해제 신호 전송 | 백업 전원/하드와이어링 | FALSE
UC-05: 세이프티 리버싱 (Anti-Pinch) | 상황 A (주행 중 버튼 조작) | 주행 중 아이가 창문 스위치를 오조작하여 창문이 닫히며 끼임 발생 | Unintended Operation | 차일드락 활성화 시 후석 윈도우 조작 스위치 동시 무효화 | 통합 락 제어 | FALSE
UC-05: 세이프티 리버싱 (Anti-Pinch) | 상황 B (자전거 접근) | 창문을 여는 도중 외부 자전거 핸들 등과 간섭/끼임 발생 | External Interference | 외부 물체와의 강한 간섭으로 모터 부하 감지 시, 즉시 작동 정지 및 윈도우 롤백(하강) 수행 | 부하 감지/롤백 | FALSE
UC-05: 세이프티 리버싱 (Anti-Pinch) | 상황 C (전원 상실) | 창문이 닫히며 신체 일부가 끼인 순간 전원 상실로 윈도우 모터 정지 | Loss of Function | 모터 전원 차단 시 물리적 마찰을 줄여 수동으로(힘으로) 창문을 밀어 내릴 수 있는 기계적 구조 허용 | 기계적 구조 | FALSE
UC-06: 하이브리드 제어 및 시각화 (Hybrid Control) | 상황 A (주행 중 버튼 조작) | 주행 중 운전자가 센터 디스플레이(AVN) 터치 실수로 차일드락 해제 메뉴 터치 | Unintended Operation | 주행 상태 진입 시 AVN 내 차일드락 해제 버튼 비활성화 (Gray-out) | 인터락/UI 제어 | TRUE
UC-06: 하이브리드 제어 및 시각화 (Hybrid Control) | 상황 B (자전거 접근) | 후측방 위험 시 디스플레이(AVN) 통신 지연으로 시각적 경고 팝업이 늦게 뜸 | Timing Failure | 시각적 경고에 의존하지 않고, 부저를 통한 청각적 경고 하드웨어 직결 제어 | 하드웨어 직결 | FALSE
UC-06: 하이브리드 제어 및 시각화 (Hybrid Control) | 상황 C (전원 상실) | AVN 및 클러스터 전원 상실로 차일드락 잠금/해제 상태 확인 불가 | Loss of Function | 도어 트림 물리 버튼에 내장된 LED 인디케이터에 보조 전원 할당하여 독립적 상태 표시 유지 | 독립적 상태 표시 | FALSE
UC-07: 위치 기반 자동 해제 (Geo-Fencing) | 상황 A (주행 중 버튼 조작) | GPS 오류로 집 반경에 들어왔다고 판단하여 주행 중 자동 해제됨 | Unintended Operation | 위치 조건이 충족되어도 반드시 '속도 0km/h 유지 3초 이상 + 기어 P단' 조건이 만족되어야 해제 | 조건 강화/인터락 | TRUE
UC-07: 위치 기반 자동 해제 (Geo-Fencing) | 상황 B (자전거 접근) | 집에 도착하여 자동 해제되었으나, 마침 옆으로 오토바이가 지나감 | Hazard Exposure | 자동 해제 신호가 발생하더라도 후측방 센서(SEA)가 위험 감지 시 해제 명령을 보류하고 경고음 발생 | 명령 보류(Override) | TRUE
UC-07: 위치 기반 자동 해제 (Geo-Fencing) | 상황 C (전원 상실) | 네트워크/GPS 모듈 전원 상실로 등록된 안전 위치 파악 불가 | Loss of Function | 위치 기반 자동 해제 기능을 즉시 일시 정지하고 기본 수동 차일드락 모드로 전환 | Fail-Safe/모드 전환 | FALSE
UC-08: 실내 조작 감지 및 알림 (Attempt Alert) | 상황 A (주행 중 버튼 조작) | 주행 중 아이가 내부 도어 핸들을 강하게 반복적으로 당김 | Unintended Operation | 도어는 물리적으로 잠금 유지하되, 운전자에게 "후석 개방 시도 감지" 팝업 및 경고음 표출 | 물리적 잠금/운전자 알림 | TRUE
UC-08: 실내 조작 감지 및 알림 (Attempt Alert) | 상황 B (자전거 접근) | 후측방 자전거 접근 중, 아이가 강제로 락을 파손시키려 하거나 손잡이를 당김 | Hazard Exposure | 전자식 락 모터의 체결 유지력을 최대로 높이고, 후석 도어 핸들에 햅틱 진동 피드백을 주어 조작 중단 유도 | 유지력 강화/햅틱 피드백 | FALSE
UC-08: 실내 조작 감지 및 알림 (Attempt Alert) | 상황 C (전원 상실) | 조작 감지 센서 전원 상실로 아이의 개방 시도를 운전자에게 알릴 수 없음 | Loss of Function | 알림 기능은 상실되더라도 기계적 잠금 장치가 물리적으로 맞물려 있어 도어가 열리지 않도록 설계 | Fail-Safe/기계적 잠금 | FALSE

</body></html><!--EndFragment-->
</body>
</html>