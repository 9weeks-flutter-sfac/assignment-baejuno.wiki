## 6일차 과제

# 과제 1. 기존 연락처 앱 리팩토링
# **Requirements**

- 스크린 제외 두 페이지가 존재합니다.
    - 연락처 상세보기 페이지, ContactDetailPage
    - 메인페이지, MainPage
- MainPage는 3개의 스크린을 가집니다.
    - 연락처, ContactScreen
    - 통화기록, HistoryScreen
    - 설정, SettingScreen
- BottomNavigationBar의 요소를 클릭시 해당 스크린으로 바뀌어 보여집니다.
- ContactScreen의 커스텀위젯인 ContactTile을 누르면 연락처 상세보기 페이지로 이동됩니다.
- ContactDetailPage 안에도 ContactTile 위젯이 포함되어 있습니다.

## **결과물**

<img src="https://github.com/9weeks-flutter-sfac/assignment-baejuno/assets/109403631/f989da0e-548f-44a7-9da0-b8aa038289bc">

# 과제 2.
**주어진 데이터를 활용하여 제시되는 결과를 만드는 코드를 작성하시오.** 

**(4-1과 4-2는 페이지 전환이 되도록 만드시오)**

```dart
var mathData = [26, 2, 9, 47, 98, 24, 43, 99, 96, 45, 35, 
			19, 37, 60, 31, 74, 26, 4, 28, 19, 59, 14, 75, 13, 
			93, 88, 64, 15, 68, 34, 96, 48, 1, 44, 14, 11, 31, 
			39, 28, 100, 22, 73, 78, 98, 36, 49, 74, 16, 35, 91, 
			14, 73, 93, 49, 3, 99, 4, 29, 86, 56, 17, 13, 97, 55, 
			94, 7, 100, 66, 59, 85, 94, 11, 16, 48, 16, 44, 75, 14, 
			17, 88, 92, 12, 49, 35, 42, 82, 19, 27, 11, 21, 34, 27, 
			47, 40, 66, 90, 99, 93, 63, 90];
```

- 4-1. **모든 요소를 아래와 같이 출력하시오. (색상은 Colors.amber)**
- 4-2. 스크롤이 가능한 형태이며 모든 수를 대상으로  
width : [수*2], height: 24 만큼의 크기를 가진 Container를 100개를 나열하는 코드를 작성하시오.

## **결과물**
<img src="https://github.com/9weeks-flutter-sfac/assignment-baejuno/assets/109403631/0ba58737-921a-4178-bc02-1d58c7f56742">

# 과제 3. 키오스크 앱 업그레이드 리팩토링

# Requirements

1. 클릭시 메뉴가 주문 리스트에 담깁니다. 이 때 Chip 위젯으로 들어가게 됩니다.
    - 각 Chip은 Delete 아이콘 버튼이 있으며, 클릭시 주문 리스트에서 삭제합니다.
2. 기존의 버튼은 **초기화하기**였으나**,** 동작하지 않는 **결제하기** 버튼으로 바뀝니다.
3. 주문 리스트가 비었다면, 하단의 **결제하기** 버튼이 표시되지 않습니다.
4. 앱바의 **분식왕 이테디 주문하기**를 더블클릭하면, 관리자 페이지로 이동하게 됩니다.

## **결과물**

<img src="https://github.com/9weeks-flutter-sfac/assignment-baejuno/assets/109403631/a96ee287-cf68-4fe3-90f9-8abfdb8cbf0b">
