1. 安装jar包到本地仓库
```
mvn -s ./settings.xml install:install-file -Dfile=./com.microsoft.z3.jar -DgroupId=com.microsoft -DartifactId=com.microsoft.z3 -Dversion=4.8.17 -Dpackaging=jar
```