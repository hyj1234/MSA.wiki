# Kafka

#1. Zookeeper 실행 ( port: 2181 )
bin\windows\zookeeper-server-start.bat  config\zookeeper.properties

#2. Kafka Server 실행  ( c:\tmp 폴더내용 삭제후 실행)  ( port: 9092)
bin\windows\kafka-server-start.bat  config\server.properties

#3. Topic 명령어 조회
bin\windows\kafka-topics.bat

# 4. Topic 생성 예> msa
bin\windows\kafka-topics.bat --create --bootstrap-server  localhost:9092  --topic  msa


# 5. Topic 리스트 보기
bin\windows\kafka-topics.bat --list --bootstrap-server  localhost:9092  

# 7. 메시지 생산자 
bin\windows\kafka-console-producer.bat  --broker-list  localhost:9092  --topic  msa

# 8. 메시지 수신자
bin\windows\kafka-console-consumer.bat  --bootstrap-server localhost:9092  --topic  msa  --from-beginning