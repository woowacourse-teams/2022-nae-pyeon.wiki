# 젠킨스 pipeline을 적용한 결과

```bash
pipeline {
    agent any
    
    stages {
        stage('Github clone') {
            steps{
                git branch: 'develop', url: 'https://github.com/woowacourse-teams/2022-nae-pyeon'
            }
        }
        
        stage('BE build'){
            steps{
                dir('backend'){
                    sh'''
                        echo build build
                        ./gradlew clean build
                    '''
                }
            }
        }
        
        stage('Transfer env_setting(deploy.sh) and jar file from Jenkins to WAS'){
            steps{
                sshagent(credentials: ['aws-naepyeon-key']) {
                    sh """
                    echo 'PID=\$(pgrep -f naepyeon)\n\nif [ -n \$PID ]; then\n\tkill -9 \$PID\n\tsleep 5\nfi\n\nexport MYSQL_URL="jdbc:mysql://192.168.4.196:3306/naepyeon?serverTimezone=Asia/Seoul&characterEncoding=UTF-8&useUnicode=true"\nexport MYSQL_USERNAME="naepyeon"\nexport MYSQL_PASSWORD="naepyeon1!"\nexport JWT_SECRET_KEY="BB0A2611421F9DFB089CCFE5AAF3526F0239A58901EB56A48362C7DFF60F608864A4E8F54E2F8C08D06CDDE2475C26428292A131FC5920FC047C71A0216DD368"\nexport JWT_EXPIRE_LENGTH="3600000"\n\nnohup java -jar -Dspring.profiles.active=deploy naepyeon-0.0.1-SNAPSHOT.jar 2>&1 &' > /var/jenkins_home/deploy.sh
                    scp /var/jenkins_home/deploy.sh ubuntu@192.168.4.92:/home/ubuntu
                    scp /var/jenkins_home/workspace/naepyeon-pipeline/backend/build/libs/naepyeon-0.0.1-SNAPSHOT.jar ubuntu@192.168.4.92:/home/ubuntu
                    """
                }
            }
        }
        
        stage('Execute deploy'){
            steps{
                sshagent(credentials: ['aws-naepyeon-key']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ubuntu@192.168.4.92 chmod 777 ./deploy.sh
                        ssh -o StrictHostKeyChecking=no ubuntu@192.168.4.92 ./deploy.sh &
                    """
                }
            }
        }
    }
}
```

# 수행과정

### 1. Github clone

```bash
stage('Github clone') {
    steps{
        git branch: 'develop', url: 'https://github.com/woowacourse-teams/2022-nae-pyeon'
    }
}
```

- clone할 깃 url과 branch를 설정한다.
    - url: https://github.com/woowacourse-teams/2022-nae-pyeon
    - branch: develop

### 2. BE build

```bash
stage('BE build'){
    steps{
        dir('backend'){
            sh'''
                ./gradlew clean build
            '''
        }
    }
}
```

- 디렉토리 backend에 있는 ./gradlew을 build한다.
    - `./gradlew clean build` : 빌드된 파일을 지운 후 빌드 실행 (./gradlew build를 실행하면 에러가 발생하기도 한다)

### 3. Transfer env_setting(deploy.sh) and jar file from Jenkins to WAS

```bash
steps{
    sshagent(credentials: ['aws-naepyeon-key']) {
        sh """
	        echo 'PID=\$(pgrep -f naepyeon)\n\nif [ -n \$PID ]; then\n\tkill -9 \$PID\n\tsleep 5\nfi\n\nexport MYSQL_URL="jdbc:mysql://192.168.4.196:3306/naepyeon?serverTimezone=Asia/Seoul&characterEncoding=UTF-8&useUnicode=true"\nexport MYSQL_USERNAME="naepyeon"\nexport MYSQL_PASSWORD="naepyeon1!"\nexport JWT_SECRET_KEY="BB0A2611421F9DFB089CCFE5AAF3526F0239A58901EB56A48362C7DFF60F608864A4E8F54E2F8C08D06CDDE2475C26428292A131FC5920FC047C71A0216DD368"\nexport JWT_EXPIRE_LENGTH="3600000"\n\nnohup java -jar -Dspring.profiles.active=deploy naepyeon-0.0.1-SNAPSHOT.jar 2>&1 &' > /var/jenkins_home/deploy.sh
	        scp /var/jenkins_home/deploy.sh ubuntu@192.168.4.92:/home/ubuntu
	        scp /var/jenkins_home/workspace/naepyeon-pipeline/backend/build/libs/naepyeon-0.0.1-SNAPSHOT.jar ubuntu@192.168.4.92:/home/ubuntu
        """
    }
}
```

1. deploy.sh를 생성한다.
2. deploy.sh를 Jenkins서버에서 WAS서버에 전송한다.
3. jar를 Jenkins서버에서 WAS서버에 전송한다.
- `echo` : 터미널의 출력 명령어
    - echo `‘입력내용’` `>` `파일명`
        - 입력내용이 파일명에 저장된다.
    
    ```bash
    PID=$(pgrep -f naepyeon)
    
    if [ -n $PID ]; then
            kill -9 $PID
            sleep 5
    fi
    
    export MYSQL_URL="jdbc:mysql://192.168.4.196:3306/naepyeon?serverTimezone=Asia/Seoul&characterEncoding=UTF-8&useUnicode=true"
    export MYSQL_USERNAME="naepyeon"
    export MYSQL_PASSWORD="naepyeon1!"
    export JWT_SECRET_KEY="BB0A2611421F9DFB089CCFE5AAF3526F0239A58901EB56A48362C7DFF60F608864A4E8F54E2F8C08D06CDDE2475C26428292A131FC5920FC047C71A0216DD368"
    export JWT_EXPIRE_LENGTH="3600000"
    
    nohup java -jar -Dspring.profiles.active=deploy naepyeon-0.0.1-SNAPSHOT.jar 2>&1 &
    ```
    
    - `“`를 사용하기 위해 `‘`로 감싼다.
    - `$`를 인식하기 위해선 `\$`를 사용한다.
    - `\n`를 사용하여 개행한다.
    - 적용한 결과
        
        ```bash
        echo 'PID=\$(pgrep -f naepyeon)\n\nif [ -n \$PID ]; then\n\tkill -9 \$PID\n\tsleep 5\nfi\n\nexport MYSQL_URL="jdbc:mysql://192.168.4.196:3306/naepyeon?serverTimezone=Asia/Seoul&characterEncoding=UTF-8&useUnicode=true"\nexport MYSQL_USERNAME="naepyeon"\nexport MYSQL_PASSWORD="naepyeon1!"\nexport JWT_SECRET_KEY="BB0A2611421F9DFB089CCFE5AAF3526F0239A58901EB56A48362C7DFF60F608864A4E8F54E2F8C08D06CDDE2475C26428292A131FC5920FC047C71A0216DD368"\nexport JWT_EXPIRE_LENGTH="3600000"\n\nnohup java -jar -Dspring.profiles.active=deploy naepyeon-0.0.1-SNAPSHOT.jar 2>&1 &' > /var/jenkins_home/deploy.sh
        ```
        
- scp
    - 파일을 전송한다.
    - scp `전송할파일명` `저장할위치`
    - deploy.sh와 jar파일을 전송한다.

### 4. Execute deploy

```bash
stage('Execute deploy'){
    steps{
        sshagent(credentials: ['aws-naepyeon-key']) {
            sh """
                ssh -o StrictHostKeyChecking=no ubuntu@192.168.4.92 chmod 777 ./deploy.sh
                ssh -o StrictHostKeyChecking=no ubuntu@192.168.4.92 ./deploy.sh &
            """
        }
    }
}
```

1. chmod를 통해 ./deploy.sh를 실행할 수 있는 권한을 준다.
2. deploy.sh를 실행한다.
- ssh접속
    - `-o` : 사용자정의옵션을 제공하는데 사용한다. 호스트별로 지정할 수 있다.
    - `StrictHostKeyChecking=no` : host key checking을 비활성한다.
        - ssh를 이용해 원격에 있는 서버에 접근할 때 해당 서버에 대한 인증을 위해 로컬에 저장해둔 키와 서버의 키를 비교하는 작업을 진행한다. (이를 비활성화 하여 ssh명령어가 인증없이 실행할 수 있도록 한다)