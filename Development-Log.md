스테이지 팀은 11월 11일 부터 작성

## 11월 4일 차량팀 개발 사항
* CarDamage(차량 손상 제어)
   * void Die() : 차량 다 파손 됐을 경우 종료
   * void  OnTriggerEnter(Collider other) : 차량 충돌 제어

* CarUIManager(차량 화면 UI)
   * Damage : 차량 손상도
   * void OnGUI() : 차량 손상도 표시

* GameManager(게임 로직 구현) 

## 11월 5일 차량팀 개발 사항
* GearManager(기어 구동 제어)
   * GearStatus(기어 상태)

* CarUIManager(차량 화면 관리)
   * Canvas, Gear, Stick 오브젝트 추가
   * 기어 상태에 따라 Stick위치 변경 구현
   * 현재 스테이지 정보 표시
   * Start UI 구현
   * End UI 구현(실패시)
   * Pass UI 구현(성공시)
   
* WheelDrive(바퀴 작동)
   * GearManager에서 GearStatus를 가져와서 토크 결정  

* CarDamage(차량 손상 제어)
   * 도착지점에 닿으면 스테이지 종료
 
* GameManager(게임 로직 구현) 
   * Scene index 생성
   * 차량 파손으로 인한 종료 이벤트 생성
   * 도착지점에 의한 종료 이벤트

## 11월 7일 차량팀 개발 사항
* GearManager(기어 구동 제어)
   * 재시작시 기어 변경 안해도 출발하는 오류 수정

* CarDamage(차량 손상 제어)
   * 도착지점에 닿으면 스테이지 종료
 
* ScoreManager(점수 제어)
   * 랭크로 점수 설정
   * Score[] - 길이가 3인 배열로 맵 별 도전과제 클리어 확인
   * 최대 점수 3점
   * getRank() - Score 배열에서 클리어 개수 리턴

* CarUIManager
   * 게임 시작 후 우측 상단 타이머 표시
   * 게임 종료 후 타이머 숨김
   * 게임 성공 후 중앙에 노란색 별로 랭크 표시

* TimeManager
   * 타이머 변수 생성
   * 게임 진행 상태에선 타이머 증가
   * 게임 준비 상태에선 타이머 초기화

## 11월 10일 차량팀 개발 사항

* CarUIManager
   * 파손도 UI 생성, 장애물에 닿을 경우에 파손도가 5씩 깎임  
   * 파손도 0 ~ 100, 0이하로 떨어지면 게임 종료

* FrontCheck
   * 차량 앞 부분이 주차 구역에 들어가 있는지 판별

* BackCheck
   * 차량 뒷 부분이 주차 구역에 들어가 있는지 판별
   * 후진 주차 여부 판별

* GearManager
   * P 누르면 게임 종료
