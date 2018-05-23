Oracle OJDBC jar Installation command

mvn install:install-file -Dfile={c:\...\ojdbc6.jar}      -DgroupId=com.oracle -DartifactId=ojdbc6 -Dversion=11.2.0 -Dpackaging=jar

        <dependency>
            <groupId>com.oracle</groupId>
            <artifactId>ojdbc6</artifactId>
            <version>11.2.0</version>
        </dependency>



Another example of External Jar installation examples:

mvn install:install-file -Dfile=com.ibm.mq.allclient-8.0.0.4.jar -DgroupId=com.ibm.mq -DartifactId=com.ibm.mq.allclient -Dversion=8.0.0.4 -Dpackaging=jar

<dependency>
      <groupId>com.ibm.mq</groupId>
      <artifactId>com.ibm.mq.allclient</artifactId>
      <version>8.0.0.4</version>
</dependency>