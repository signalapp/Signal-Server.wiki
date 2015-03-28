* see also https://github.com/WhisperSystems/TextSecure-Server/issues/5
* see also https://github.com/WhisperSystems/TextSecure/wiki/How-to-use-TextSecure-without-Google-Play-Store-and-using-your-own-TextSecure-server
* The server code repository is [here](https://github.com/WhisperSystems/TextSecure-Server).

To setup your own server a few things are required on your machine:

1. Java JDK
2. Redis
3. Memcached
4. PostgreSQL (or possibly any other SQL Server)

Furthermore Accounts with Gcm, Amazon S3 and Twilio are required, but can be made optional with few changes in the code.

Once the requirements are installed, continue with the following:

1. git clone https://github.com/WhisperSystems/TextSecure-Server.git
2. cd into the TextSecure-Server directory
3. cp config/sample.yml local.yml
4. edit the local.yml with your details
5. compile server with `mvn package`
6. initialize account database with `java -jar PATH-TO-JAR accountdb migrate local.yml`
7. initialize message store with `java -jar PATH-TO-JAR messagedb migrate local.yml`
8. start server with `java -jar PATH-TO-JAR server local.yml`
