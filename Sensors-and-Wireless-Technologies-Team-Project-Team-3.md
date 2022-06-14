# Contents
1. [Introducing the application](#introducing-the-application)
2. [Weekly report](#weekly-report)

## Introducing the application
![센서](https://user-images.githubusercontent.com/75434746/173495160-abfbe1f6-43c0-4e87-a96a-f14495341574.jpeg)
![센서 2](https://user-images.githubusercontent.com/75434746/173495172-9f0eb60b-0248-4094-8723-5bf64a4b34d7.jpeg)
![센서 3](https://user-images.githubusercontent.com/75434746/173495176-a74f556c-71c2-4740-8c84-184f9c54d5b8.jpeg)
![센서 4](https://user-images.githubusercontent.com/75434746/173495180-0ce5d886-db46-4a2d-96df-79d9df23b45a.jpeg)
![센서 5](https://user-images.githubusercontent.com/75434746/173495189-caec7d49-fbb9-4590-a7f9-bf92f9240523.jpeg)
![센서 6](https://user-images.githubusercontent.com/75434746/173495192-95e8e6eb-4efc-4301-bdf9-45b35e19e6d1.jpeg)
![센서 7](https://user-images.githubusercontent.com/75434746/173495193-dac40dde-7ff7-4b31-ba76-cbd82296a1ce.jpeg)
![센서 8](https://user-images.githubusercontent.com/75434746/173495195-52cfa8f9-c53f-4755-a116-b152c3205a32.jpeg)
![센서 9](https://user-images.githubusercontent.com/75434746/173495197-5e98374d-3026-4f3c-a9f3-9231788d34f0.jpeg)
![센서 10](https://user-images.githubusercontent.com/75434746/173495198-29ac805f-0c17-4744-bd12-f519dd1f4eff.jpeg)
![센서 11](https://user-images.githubusercontent.com/75434746/173495202-459ee83e-b1c7-4b52-9e34-5762bce2f525.jpeg)
![센서 12](https://user-images.githubusercontent.com/75434746/173495223-a5a39f17-6835-427e-8c9f-4e4b9fc4d7bb.jpeg)
![센서 13](https://user-images.githubusercontent.com/75434746/173495234-18f62e64-7198-4f2d-b7b2-2632e1b2c180.jpeg)
![센서 14](https://user-images.githubusercontent.com/75434746/173495238-28c567aa-32b0-40f2-aa31-b9bb37dc6eea.jpeg)
![센서 15](https://user-images.githubusercontent.com/75434746/173495240-8a0e2953-6555-432a-8cee-d3500ccf846e.jpeg)


## weekly report

### 9 week
1. Select approaches
   - The given approach is Fingerprinting and Geometric approach
   - Select Fingerprinting through a meeting
   - Fingerprinting is an approach that stores signal strength combinations received from APs for each location and determines their location based on the values stored at a specific location
   - Geometric approaches generate a mathematical model of signal propagation properties, where devices use this model to triangulate/multiple/triangulate positions using measurements
   - Fingerprinting is an easy way to collect data when working on a team project because it is easy to implement and users can contribute to data and build data
2. App planning - Map
    - The most intuitive application for the user to use the location identification function is the map
    - We decided to make an app based on the map provided by the professor

### 10 week
1. Role Distribution
   - Distributing roles of PM, PL, Developer and DA is likely to be necessary to carry out projects efficiently
   - PL: 안해빈 is responsible for collecting, processing and developing resources for app development
   - Developer: 김동민 is responsible for detailed code analysis, code writing, and overall development
   - DA: 박재석 is responsible for app analysis, data collection and processing
   - PM: 조현서 is responsible for overall code analysis, leading and organizing meetings

2. Discuss how to implement the app
   - Discuss how users will collect data and show features to users
   - Data is determined by storing it on own's device without using a separate database
     - Because team projects require data collection from individual devices and measurement of accuracy, consideration is given for a short project duration
     - Since the database can be utilized for future app expansion, the current development phase decides to store it on the device

### 11 week
1. Selection of open source
    - Analyze the open sources that you have studied and decide to use the open sources that you think are best suited to
    - https://github.com/SensorsTeam3/wifi-indoor-sensing
2. App UI/UX Conference
   - The UI/UX that users experience before using the function is important, so we decide on the UI/UX based on the reference we have researched

### 12 week
1. Map schematic & classroom timetable added
   - As the supply and demand of drawings becomes difficult, it is impossible to produce apps considering UI
   - From the idea of checking the timetable attached to each room using a smartphone, it is decided to add a timetable for each room
2. Map modeling and class schedule supply and demand
3. Start development
   - Start developing apps using open source and temporary data
4. Temporary data collection
   - In order to collect and utilize data from real apps, we decided to collect data with a demo app based on open source

### 13 week
1. Conducting a test with temporary data
2. Compare algorithms based on test results
    - Ensure WKNN algorithms are most accurate
    - When checking the location, there are several points with relatively high similarity, and in this case, the location estimation error is small only when the K value is increased relatively and the average is calculated, so the test is carried out while raising the K value


# 센서와 무선 네트워크 팀 프로젝트 3조

## 주간 회의록

### 9 week
1. 접근법 선택 - Fingerprinting
   - 주어진 접근법은 Fingerprinting과 Geometrical approach 두 가지
   - 회의를 통해 Fingerprinting 선택
   - Fingerprinting은 위치마다 AP에서 받는 신호세기 조합들을 저장해놓고 특정 위치에서 저장해놨던 값을 토대로 위치를 파악하는 접근법
   - Geometrical approach는 신호 전파 속성의 수학적 모델을 생성하고, 장치가 이 모델을 사용하여 측정값을 사용하여 위치를 삼각측량/다중측량/삼각측량하는 접근법
   - 구현이 쉽고, 이용자들이 데이터에 공헌할 수 있어 데이터를 구축해나갈 수 있다는 점에서 팀 프로젝트를 수행할 때 데이터를 수집하기에 용이하다는 의견으로 Fingerprinting 접근법을 택함

2. 앱 구상 - 지도
    - 위치를 파악하는 기능을 가장 직관적으로 이용자가 활용할 수 있는 앱은 지도일 것으로 판단
    - 교수님께서 제공해주시는 지도를 바탕으로 앱을 만들기로 결정

### 10 week
1. 역할 분배
    - PM, PL, Developer, DA의 역할을 분배하는 것이 효율적으로 프로젝트를 수행하는데 필요할 것 같다는 의견으로 역할을 분배함
    - PL: 안해빈은 앱 개발에 필요한 리소스 수집 및 가공과 개발 담당
    - Developer: 김동민은 코드의 자세한 분석과 코드 작성 및 전반적인 개발 담당
    - DA: 박재석은 앱 분석과 데이터 수집 및 가공 담당
    - PM: 조현서는 전반적인 코드 분석과 회의 주도 및 회의록 정리 담당

2. 앱 구현 방법 논의
    - 앱 사용자가 어떻게 데이터를 수집하고 앱 사용자에게 어떻게 기능을 보여줄 것인지 논의
    - 데이터는 별도의 데이터베이스를 사용하지 않고 사용자의 기기에 데이터를 저장하는 방식으로 결정
      - 팀 프로젝트에서 요구하는 사항이 개인의 기기에서 데이터를 수집한 후 정확도를 측정하는 것이기 때문에 짧은 프로젝트 기간을 고려
      - 추후 앱 확장 시 데이터베이스를 활용할 수 있기 때문에 현재 개발 단계에서는 기기에 저장하는 것으로 결정

### 11 week
1. 오픈 소스 선정
    - 각자 조사해온 오픈 소스들을 분석해보고 가장 적합하다고 생각되는 오픈 소스를 선정하여 활용하기로 결정
    - (오픈소스 깃헙 주소)
2. 앱 UI/UX 회의
    - 사용자가 기능을 이용하기 전에 먼저 경험하는 UI/UX가 중요하다고 생각하기 때문에 각자 조사해온 레퍼런스를 토대로 UI/UX를 결정함

### 12 week
1. 지도 도식화 & 강의실 시간표 추가
   - 도면 수급이 힘들어져서 UI를 고려한 앱 제작이 불가능
   - 강의실마다 붙어있는 시간표를 스마트폰을 활용해 확인하는 아이디어에서 강의실별 시간표 추가하는 것으로 결정
2. 지도 모형화 & 강의실 시간표 수급
3. 개발 시작
    - 오픈 소스와 임시 데이터를 활용하여 앱 개발 시작
4. 임시 데이터 수집
    - 실제 앱에서 데이터를 수집하고 활용하기 위해 오픈 소스를 토대로 한 데모 앱으로 데이터를 수집해보기로 함

### 13 week
1. 임시 데이터를 통한 테스트 진행
2. 테스트 진행 결과를 토대로 알고리즘 비교
    - WKNN 알고리즘이 가장 정확도가 높은 것을 확인
    - 위치를 확인할 때는 유사도가 상대적으로 큰 지점들이 여러 개인 경우로, 이 경우 K 값을 상대적으로 크게 하여 평균을 구해야 위치 추정 오차가 작게 되므로, K 값을 올리며 테스트를 진행함

