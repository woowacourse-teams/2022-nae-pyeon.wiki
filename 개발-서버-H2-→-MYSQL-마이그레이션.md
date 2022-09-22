### 문제 상황

- 개발 서버와 배포 서버의 DB 환경이 달라 실제 운영 환경을 테스트할 수 없음
    - 실제로 개발 서버는 H2 database, 배포 서버는 MySQL을 사용중이었는데, H2는 readonly 옵션이 적용되지 않아서 개발 서버에선 문제되지 않았지만 실제 배포 서버에서 readonly로 작동해 문제가 발생한 적이 존재 → 버그 hotfix가 많아짐
    - 배포 서버 환경과 달라서 성능 테스트 결과의 신뢰성이 떨어짐
    - 분리된 환경에 모두 동일하게 DB 테이블을 세팅해줄 수 있다는 Flyway 장점을 챙기지 못하고 있음

### 해결 방법

1. 배포 서버는 MySQL을 사용중이므로 배포 서버의 ec2에서 AMI를 생성한다.

    a. 참고: [https://docs.aws.amazon.com/ko_kr/toolkit-for-visual-studio/latest/user-guide/tkv-create-ami-from-instance.html](https://docs.aws.amazon.com/ko_kr/toolkit-for-visual-studio/latest/user-guide/tkv-create-ami-from-instance.html)
2. 개발 서버 DB ec2를 배포 서버 AMI 선택하여 생성한다. (EC2 세팅 및 데이터 복제)
3. 개발 서버 DB는 배포 서버 DB와 동일하게 변경됐지만, 아직 WAS와 연결되진 않았다.
4. develop.yml을 MySQL로 변경한다.

    a. 참고: https://github.com/woowacourse-teams/2022-nae-pyeon/pull/457

5. CD 툴 (Jenkins)에서 MySQL 환경변수를 export해주도록 세팅한다.

```java
stage('Transfer env_setting(deploy.sh) and jar file to WAS'){
    steps{
        sshagent(credentials: ['aws-naepyeon-key']) {
            sh """
                echo 'PID=\$(pgrep -f naepyeon)\n\nif [ -n \$PID ]; then\n\tkill -9 \$PID\n\tsleep 5\nfi\n\nexport MYSQL_URL="jdbc:mysql://{ec2_db_dev_private_ip}:3306/naepyeon?serverTimezone=Asia/Seoul&characterEncoding=UTF-8&useUnicode=true"\nexport MYSQL_USERNAME={MYSQL_USERNAME}\nexport MYSQL_PASSWORD={MYSQL_PASSWORD}\nexport {another configuration variables}\n\nnohup java -jar -Dspring.profiles.active=develop naepyeon-0.0.1-SNAPSHOT.jar 2>&1 &' > /var/lib/jenkins/deploy.sh
                scp -o StrictHostKeyChecking=no /var/lib/jenkins/deploy.sh ubuntu@{ec2_was_dev_private_ip}:/home/ubuntu
                scp /var/lib/jenkins/workspace/backend-develop/backend/build/libs/naepyeon-0.0.1-SNAPSHOT.jar ubuntu@{ec2_was_dev_private_ip}:/home/ubuntu
            """
        }
    }
}
```

### 느낀 점

- MySQL 로 운영되는 환경이 없었다면, 그리고 ec2 개수가 제한된 환경이었다면 마이그레이션하는 데에 더 힘들었을 것
- 환경변수 주입만 작성해주면 자동으로 배포해주는 CD 툴 적용의 편리성을 다시 한 번 깨닫게 됨