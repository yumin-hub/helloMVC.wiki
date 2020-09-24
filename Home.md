# 3주차 실습과제 helloMVC 보고서

> ## controller

### DoLogin.java
* login에 대한 server의 처리
* id,password값을 getParameter로 받음
* CustomerService에 login 가능한 이용자인지 확인하여 로그인 기능 여부 판단

### DoRegister.java

* id,pw,name,gender,email값을 받음
* customer 객체에 request로 넘겨받은 정보를 저장

### Home.java

* request로 action값을 넘겨받음
* action값에 따라 로그인 혹은 회원가입 페이지로 이동

> ## model
### Customer.java
* id, password, name, gender, email에 대한 정보를 가짐
* lombok 라이브러리를 이용하여 복잡한 코드 간단화

> ## service
### CustomerService.java
* HashMap : 이용자들을 관리
* addCustomer : Map에 이용자를 추가
* findCustomer : id에 해당하는 이용자가 있는지 확인
* login : id, password와 일치하는 이용자가 있는지 확인

> ## view
### error.jsp
* 오류 발생시 화면
* go to home page 클릭 시 index.jsp로 이동 
### loginFail.jsp
* 로그인 실패에 대한 페이지
### loginForm.jsp
* id, password를 입력
* login(submit)누르면 doLogin.java 호출
### loginSuccess.jsp
* 로그인 성공 시 나타나는 페이지
### registerFail.jsp
* 회원 가입 실패에 대한 페이지
### registerForm.jsp
* id,pw,gender,email,name을 입력 받아 doRegister.java로 넘김
### registerSuccess.jsp
* 회원가입 성공 시 나타나는 페이지
***

### index.jsp
* 이용자가 login 혹은 register를 선택하여 해당 페이지로 이동







