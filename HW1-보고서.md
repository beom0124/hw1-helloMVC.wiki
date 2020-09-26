 HW1 보고서   컴퓨터공학부 1891183 남규범

우선, 가입하는 사람의 정보를 얻기 위해, WebContent/view 경로에 registerForm.jsp파일을 생성하였습니다.
registerForm에서 받은 정보들을 doRegister라는 서블릿으로 post방식을 통해 전송하였습니다.
doRegigster 에서는 request.getParameter 를  통해 입력받은 정보들을 String 형태로 저장한 후 , Customer 객체를 생성하면서 정보를 넣었습니다.
이후 service.addCustomer를 통해 고객을 추가하였고 에러 처리를 한 후 가입에 성공하면 WebContent/view 경로에 생성한 registerSuccess.jsp 에서 가입 성공 사실을 나타내도록 하였습니다. 가입 이후 로그인 성공까지 확인하였습니다. 
