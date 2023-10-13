## 12일차 과제

# 과제 1. 키오스크 앱 업그레이드 - 2
# **Requirements**
- 음식리스트는 다음의 API 주소에서 가져올 수 있습니다.
    - http://52.79.115.43:8090/api/collections/options/records
    - 속성값 items에 List<Map> 형태로 메뉴를 받아올 수 있습니다.
- 음식을 클릭하면, 주문리스트에 저장함과 동시에 앱 데이터에도 저장될 수 있도록 합니다.
- 주문 리스트의 Chip 의 삭제버튼을 누르면 앱 데이터에도 새로 저장될 수 있도록 합니다.
- 이 때, 앱 데이터를 저장하는 패키지는 **shared_preferences** 를 사용하여 해결합니다.
- **해당과제는 새로고침을 해도 주문리스트가 남아있는지가 핵심입니다.**


# 과제 2. 다음의 URL에 네트워크 요청을 보내고, 얻은 데이터를 Class를 통해 생성할 수 있도록 만드시오.
# **Requirements**

-https://sniperfactory.com/sfac/http_json_data
- 이 때 제작하는 Class 명은 자유입니다.
- 받아온 네트워크 데이터를 Class에 적용시키고 플러터를 사용하여 다음의 화면을 제작합니다.

<img width="250" height="500" alt="20231010_173556" src="https://github.com/9weeks-flutter-sfac/assignment-baejuno/assets/109403631/8da630f5-7892-4745-811c-122d53d6066a">



