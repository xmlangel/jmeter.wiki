Mac 에서 테스트 했다.

JAVA_HOME
경로는 아래와 같이 나온다. 버전에 맞게 확인 하면된다.
```
cd /Library/Java/JavaVirtualMachines/jdk1.8.0_151.jdk/Contents/Home/
```

.profile 이나 .bashrc 쪽에 JAVA_HOME 을 추가 해준다.

JAVA_HOME 설정 
```
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_151.jdk/Contents/Home
PATH=PATH=$PATH:$HOME/bin:$JAVA_HOME/bin
```

```
export JAVA_HOME=/data/jdk1.7.0_80
PATH=$PATH:$HOME/bin:$JAVA_HOME/bin
```