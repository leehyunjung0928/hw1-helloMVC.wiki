기존에 있던 코드에서 DoRegister.java, registerForm.jsp, registerSuccess.jsp를 추가하여 완성하였습니다.

싱글톤의 스레드를 공유하며 인스턴스에 customer 정보를 저장하는 방식으로
registerForm.jsp에서는 customer의 id, password, name, gender, email 정보를 입력받아 submit을 하게 되면 
<form action="/helloMVC/DoRegister" method="post"> 으로 인해 DoRegister로 넘어갑니다.

DoRegister에는 입력받은 customer 정보들을 getParameter 메소드로 받는 동시에
customerService의 getInstance 메소드로 service객체를 생성하고,
getParameter 로 받아온 정보를 저장한 customer 객체도 생성한 후 addCustomer 메소드로 정보들을 인스턴스에 저장합니다.
이 때 null 값이 아니면 registerSuccess.jsp로 이동합니다.

registerSuccess에는 등록에 성공하면 You registered successfully. 라는 문구를 띄우고 index.jsp로 돌아가 로그인을 할 수 있습니다.

