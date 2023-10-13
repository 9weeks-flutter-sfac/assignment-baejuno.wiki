## 14일차 과제

# 과제 1. Todo 앱 만들기
### 다음의 공개된 API를 분석하고, 클래스를 활용하여 적용 후 해야할 일을 보여주는 앱을 다음과 같이 만드시오.


# **Requirements**
- https://dog.ceo/api/breeds/image/random](https://jsonplaceholder.typicode.com/todos

- **반드시 Todo 클래스를 만들고 Serialization을 진행할 수 있도록 하시오.**
- **AppBar는 다음의 조건을 따라 만들도록 하시오**
    1. Blur 효과를 넣어 body의 내용이 흐릿하게 보여질 수 있도록 디자인하시오.
    2. Actions에는 다음의 기능이 포함되어있는 아이콘을 제작하시오
        - Filter 아이콘 :
            - 클릭시 아래서 필터를 설정할 수 있도록 시트 위젯이 켜진다.
            - 필터가 적용되면 화면에 보이는 데이터의 종류가 바뀐다.
            - (필터선택시 아래에서 올라오는 안내문구는 선택사항임)
        - Refresh 아이콘 :
            - 클릭시 네트워크에 데이터를 한 번 더 요청하여 리스트에 재적용한다.
- **각 Post를 보여주는 Widget은 다음의 조건을 따라 만들도록 하시오**
    1. 완료된 상태의 Post라면, 초록색 배경에 체크버튼의 아이콘이 보여지도록 한다.
    2. Dismissable 위젯을 활용하여 옆으로 슬라이드 했을 때, 리스트에서 사라지도록 한다.
        1. **추가적으로, Dismissable 위젯의 key 속성이 의미하는 바를 정리하시오.**

<img src="https://github.com/9weeks-flutter-sfac/assignment-baejuno/assets/109403631/b97426a4-3613-4408-b166-01bb5e5c7a05">

# 과제 2. 프로필 앱 만들기

### 다음의 공개된 API를 분석하고, 클래스를 활용하여 적용 후 연락처를 보여주는 앱을 다음과 같이 만드시오.

# **Requirements**

- https://jsonplaceholder.typicode.com/users
- **반드시 Profile 클래스를 만들고 Serialization을 진행할 수 있도록 하시오.**
- **각 사람별 이미지를 CircleAvatar를 통해 보여주도록 한다.**
    - 이 때, 해당 API에는 프로필이미지가 없으므로 다음의 이미지 URL을 활용한다.
        - https://xsgames.co/randomusers/assets/avatars/male/{번호}.jpg

        - 위 URL에 들어가는 {번호}에는 유저ID를 넣어 사용할 수 있도록 한다.
- **애니메이션 효과를 적절히 사용하여 최대한 위 결과물과 비슷하도록 만드시오.**
- **네트워크에 통신하여 데이터를 가져오는 것은 첫 페이지(리스트 보여주는 페이지)에만 할 수 있도록 한다.**

<img src="https://github.com/9weeks-flutter-sfac/assignment-baejuno/assets/109403631/4d410aae-462d-445f-8dea-ecb9df26c668">

# 과제 3. 단어 사전 앱 만들기

### 다음의 공개된 API를 분석하고, 클래스를 활용하여 적용 후 해야할 일을 보여주는 앱을 다음과 같이 만드시오.

# **Requirements**

- https://api.dictionaryapi.dev/api/v2/entries/en/{검색어}
- **반드시 Dict 클래스를 만들고 Serialization을 진행할 수 있도록 하시오.**
    - 필요한 요소만을 클래스에 적용하는 것은 허용되지만,
    최대한 많은 데이터를 가져올 수 있도록 한다.
- 이 때, 만약 검색어가 존재하지 않는 단어로 서버에서 정상적인 응답을 못받았을 경우는 아무 것도 출력되지 않도록 한다.
- 검색어를 입력하고 엔터를 누르면 (TextField의 onSubmitted) 주어진 API를 통해 검색하도록 한다.
    - 이 때, 결과는 아래에 커스텀 위젯을 최대한 활용하여 보여줄 수 있도록한다.
    - 커스텀 위젯은 최대한 분할되어 있을수록 좋다.
        - 예) MeaningCard..

<img src="https://github.com/9weeks-flutter-sfac/assignment-baejuno/assets/109403631/5a8553de-a43d-4ce7-85e4-9f6e64f9c75e">
