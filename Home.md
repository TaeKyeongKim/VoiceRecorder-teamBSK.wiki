# 요구사항 분석

- Main 화면  :
    - FireBase FireStorage DB 세팅
    - FireBase FireStroage DB 연결
    - 오디오 파일 저장방법 → UserDefault? Realm?
    - 필요한 EndPoint 구현 (Fetch, Upload)
    - 네트워크 레이어 구현 (URLSession, NetworkError, requestMethods)
    - DateFormattter, timeFormatter  구현
    - DTO 구현
    - 테이블 뷰 & 셀 구현 datasource
    - 내비게이션 바 버튼, 액션 구현
    - tableView Delegate 구현
    - TableView Cell swipe to delete 구현 (Update)
    - (Fetch, Upload, Update) 기능 구현
    
- Add 화면:
    - 녹음 전
        - 녹음 진행/정지 버튼에서 `진행모드` 로 활성화
            - 버튼 누르면 녹음 시작하는 기능 구현
        - 나머지 버튼(재생/일시정지 버튼, 5초전후이동 버튼) 비활성화
    - 녹음 중
        - 녹음이 시작되었다고 알려주기
        - 녹음 진행/정지 버튼에서 `정지모드` 로 활성화
            - 버튼 누르면 녹음 종료하는 기능 구현
        - 나머지 버튼(재생/일시정지 버튼, 5초전후이동 버튼) 비활성화
    - 녹음 완료 후
        - 녹음 진행/정지 버튼에서 `진행모드` 로 활성화
        - 녹음 내용 FireStorage에 업로드
        - 저장이 완료되었다고 알려주기
        - 진행되고 있는 녹음의 파형 나타내기
        - 녹음된 전체시간 표시하기
        - 녹음 재생 상태 나타내기
        - 재생/일시정지 버튼, 5초전후이동 버튼 활성화
            - 녹음된 내용 재생/일시정지 기능 구현
            - 녹음된 내용 5초전후이동 기능 구현
    - 녹음하는 중에 화면 종료 시
        - Alert으로 정말 저장하지 않고 끝낼건지 물어보기
    - 녹음 완료후 새로 녹음 시
        - `녹음 전` 상태로 되돌아 가기

- Play 화면
    - 선택된 녹음 파일 재생(5초 전, 후 및 일시정지 및 실행)
    - 녹음 파일 재생 시 현재 위치를 표현하는 view        
![ㅇ](https://user-images.githubusercontent.com/36659877/175891028-1c2e13d7-d502-4135-adcc-e94021fa767c.png)        

    - 볼륨 조절 슬라이드를 통해 볼륨 조절 설정
    - 음의 pitch 값 설정을 통한 목소리 변형 기능(Segmented Controller)