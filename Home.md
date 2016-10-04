helloMVC프로젝트
1.CustomerService를 통해 맵을 이용하여 registerForm으로 부터 온 정보를 저장하고
  loginForm으로 부터 온 정보를 확인하여 주는 역할을 한다.
2.Home서블릿을 이용해 registerForm과 loginForm중 어떤 페이지로 이동할지 정한다. 
3.DoLogin서블릿은 loginForm으로 부터 읽어들인 정보들을 CustomerService를 통해 loginFail페이지와 loginSuccess페이지 중 하나를 호출.
4.DoRegister서블릿 registerForm으로 부터 읽어들인 정보들을 CustomerService를 통해 저장하고 registerSuccess페이지를 호출한다.