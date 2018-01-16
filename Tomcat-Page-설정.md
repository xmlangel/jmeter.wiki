Tomcat 경로에서 환경변수를 설정해준다.
나같은 경우 Tomcat 위치에서 하위로 들어가서 실행해주는 스크립트를 작성해서 실행한다.

```
#!/bin/sh
export CATALINA_HOME=$(pwd)
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_151.jdk/Contents/Home/
(
cd  bin
./start.sh
)
```

user name 과 password 를 추가해준다.

Tomcat경로/conf/tomcat-user.xml 에 아래 정보 입력 후 톰켓 실행

````
<user name="username" password="password" roles="manager-gui" />
````
