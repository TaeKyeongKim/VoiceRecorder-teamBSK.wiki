# 프로젝트 VoiceRecorder
> **2022-06-27 ~ 2022-07-09**

## 🗣️스크럼

`9:00 ~ 10:00` 

- 어제 작업내용 (간략하게)
- 오늘 할일 (간략하게)
- 그외 협의 사항
- 컨디션 공유도 가능

---

## 📏그라운드 룰

- 코어 타임 : 10:00 ~ 21:00
- 코어타임 외 급한 용무시: Discord DM?
- [스크럼] 진행중 PR 확인 및 리뷰 작업
- [스크럼] 하루 진행할 기능 나누어 가지고
- [코어타임] 개발, 자신이 맏은 기능 완료시 다같이 PR 리뷰 및 반영
- 기능 구현중 막히거나 에러가 나는 사항이 있다면 Bug Issue 로 만들기
---

## 👥Team Member

- 브랜뉴
    - GitHub ID : [https://github.com/Brandnew-one](https://github.com/Brandnew-one)
- Shin
    - GitHub ID :  [https://github.com/dongeunshin](https://github.com/dongeunshin)
- Kai
    - GitHub ID : TaeKyeongKim [https://github.com/TaeKyeongKim](https://github.com/TaeKyeongKim)
---

## 📄Convention
### Git

- 브랜치 컨밴션 :  {feature}/{some_Name}
- Commit
    - `feat` = 주로 사용자에게 새로운 기능이 추가되는 경우
    - `fix` = 사용자가 사용하는 부분에서 bug가 수정되는 경우
    - `docs` = 문서에 변경 사항이 있는 경우
    - `style` = 세미콜론을 까먹어서 추가하는 것 같이 형식적인 부분을 다루는 경우 (코드의 변화가 생산적인 것이 아닌 경우)
    - `refactor` = production code를 수정하는 경우 (변수의 네이밍을 수정하는 경우)
    - `test` = 테스트 코드를 수정하거나, 추가하는 경우 (코드의 변화가 생산적인 것이 아닌 경우)
    - `chore` = 별로 중요하지 않은 일을 수정하는 경우 (코드의 변화가 생산적인 것이 아닌 경우)
    
    ```
    [#issueNumber] {Commit키워드}: 작업 제목
    
    예)[#1] feat: What did
    ```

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