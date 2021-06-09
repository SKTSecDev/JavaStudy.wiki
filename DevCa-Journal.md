# 목차 
[1. Java](#자바-개요)

[2. Github](#Github)

[3. Markdown](#Markdown)
___
# Journal 개요
 - 개발 역량 확보의 시행착오를 기록함으로써 참여자들에게 노하우 정보와 간접 경험을 제공하고자 합니다. 
 - 페이지 제목의 약어 : DevCa Journal(Development Capability Journal)
 - 작성 툴 : Github Wiki(markdown)
 - 자료 참조법 : 최신 업데이트가 상단에 위치함, 주요 내용은 목차 참조 
___
# 상속 기능의 동작 이해 
  1) 묵시적 초기화 
     - 부모 클래스를 상속 시에 부모를 객체화를 하며, 이때 super()가 묵시적 동작

# 모듈화의 Tradeoff
  - 재사용성과 유지보수성(복잡도)의 트레이드오프 고려 
  - 모듈화가 세분화 될수록 재사용성은 높아지나, 유지보수의 복잡도는 높아짐(여러 모듈에 걸쳐 코드 해독/이해 필요)

# 자바의 객체지향 특징
- 상속 
  - 다중 상속을 허용하지 않음 : 개발자 실수 방지를 위한 자바의 사상 
  - 부모의 private 필드와 메소드는 상속의 대상이 아님 : private이므로 상속해 주지 않음
  - final은 상속 불가하며, 오버라이딩도 불가 : 말 그대로 최종이라 추가 변경 진행 불가
- 다형성 : 자식은 부모 타입으로 표현 가능( 자식은 자식 타입이면서 부모 type 이기도 함)
  - 예시) A  b = new B    // A가 부모 클래스, B가 자식 클래스 (자식 타입이면서 부모 타입이다)
# 언어별 비교 
- 프로그래밍 언어별로 용법 확인 가능 
<img width="880" alt="langcompare" src="https://user-images.githubusercontent.com/61168313/120980360-820d9880-c7b1-11eb-84f9-2ce7da7a3e15.png">

___

# Short circuit
- 개념 : - 빠르게 끝내기(앞선 연산에서 종료하고 뒷 연산까지 진행하지 않음)
<img width="880" alt="shortcircuit" src="https://user-images.githubusercontent.com/61168313/120980580-b4b79100-c7b1-11eb-88ba-dfd948a140f0.png">
  
# 변수 할당 공간의 차이 
<img width="880" alt="logicalopr" src="https://user-images.githubusercontent.com/61168313/120980468-9baee000-c7b1-11eb-9a1a-38c64d36be87.png">

  - isSame1 : True(String pool 영역으로 동일한 공간) --> Flyweight pattern(중복이 있으면 한 곳에)
  - isSame2 : True(String pool 영역) 
  - isSame3 : False(String pool영역, Heap영역)
  - isSame4 : False(다른 공간)

# Markdown 
 - 개념 : plain text로 설명서 등 쉽게 작성 가능한 마크업 언어 
 - 사용법 영상(6분) [youtube](https://www.youtube.com/watch?v=kMEb_BzyUqk)
 - 사용법 : [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)
 - 샘플 : [heading, paragraph, list, bold/italic, table, image, code, task lists](https://github.com/dream-ellie/markdown)
 - vscode에서 사용하기 
   <img src="https://user-images.githubusercontent.com/61168313/121269036-0ff49b00-c8fa-11eb-9322-399be5fb1736.png" width="880">

# Github
 - IntelliJ에서 연결하기
   - 
   - 1) local PC에서 만든 프로젝트를 github로 push하기 

      <img src="https://user-images.githubusercontent.com/61168313/120950711-47d8d280-c782-11eb-86bd-dc105f4aa2a9.PNG" width="880">


      ```git
         $ git remote add origin URL   
      ```
    - 2) **New> Project from version control system**
      <img src="https://user-images.githubusercontent.com/61168313/120948850-13631780-c77e-11eb-9c7f-857a569c0b25.png" width="880">




# 개발 IDE 
 - Java 개발 : 일반적으로 [IntelliJ](https://www.jetbrains.com/ko-kr/idea/download/download-thanks.html?platform=windows&code=IIC) 를 많이 사용
# 자바 개요
# 자바에서 Package
 - 개념 : 클래스들의 구분 
 - 용도 : 라이브러리간의 구분(고유성)
 - 표현 : 도메인 부여 방식( 예 : com.skt. --> 도메인 역순)
 - 사용 : import 패키지명 ( import java.util.*, import java.sql.*, import static java.lang.System.out)
# JVM
 - 역할 : 기계어 번역 + 실행
 - 메모리 영역 : Stack, code, data, heap 
# static
 - 기능 : class 로딩시에 메모리에 로딩 
 - 메모리 영역 : data영역 
# OOP, OOAD
 - OOP : 프래그래밍
 - OOAD : 설계
# 클래스 구성요소 
 - 필드(field)
 - 생성자(constructor)
 - 메소드(method)


[목차로](#목차 )