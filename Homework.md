* index.jsp : 처음에 보여지는 부분
* home 서블릿이 수행되면 서블릿을 상속받는다.
  index태그에 doget dopost를 지정하지 않았기 때문에 default값으로 doGet을 써준다.
* action파라미터에서 login이면 loginForm, register이면 registerForm으로 간다.
* loginForm.jsp에서 아이디와 비밀번호를 입력하면 doLogin.url로 넘어간다.
  get으로 하면 url표시가 되기때문에 post로 설정.
  doLogin으로 넘어가면 DoLogin.java에 있는 doPost메서드가 수행된다.
* RegistrationForm.jsp도 post로 설정하며 checkCustormer를 통해 가입여부를 확인한다.
* CustomerService는 doLogin과 doregister에 접근하는 클래스이다.