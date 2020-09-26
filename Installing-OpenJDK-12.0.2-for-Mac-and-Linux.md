# For Linux (Ubuntu <= v18.04)
1. Download `OpenJDK 12.0.2` from [here](https://download.java.net/java/GA/jdk12.0.2/e482c34c86bd4bf8b56c0b35558996b9/10/GPL/openjdk-12.0.2_linux-x64_bin.tar.gz)  
  
2. Create the /usr/java directory:  
`sudo mkdir /usr/java`  
3. Navigate to the directory where the archive was downloaded and move the archive to the new directory:  
`mv openjdk-12.0.2_linux-x64_bin.tar.gz /usr/java  `  
4. Go to this directory:  
`cd /usr/java`  
5. Unpack archive:  
`sudo tar -xzvf openjdk-12.0.2_linux-x64_bin.tar.gz`  
6. Set the environment variables, for this open the `/etc/profile` file and add the text mentioned below to the end of the file:  
```
JAVA_HOME=/usr/java/jdk-12.0.2  
PATH=$PATH:$HOME/bin:$JAVA_HOME/bin  
export JAVA_HOME  
export JRE_HOME  
export PATH
```   
7. Check Java version:  
`java -version`  

# For Mac  
1. Download `OpenJDK 12.0.2` from [here](https://download.java.net/java/GA/jdk12.0.2/e482c34c86bd4bf8b56c0b35558996b9/10/GPL/openjdk-12.0.2_osx-x64_bin.tar.gz)  
2. Navigate to the directory where the archive was downloaded and extract the file  
`tar -xzvf openjdk-12.0.2_osx-x64_bin.tar.gz`  
3. Install the JDK  
`sudo mv jdk-12.0.1.jdk /Library/Java/JavaVirtualMachines/`
4. Check java version:  
`java -version`
5. In case you do not see `openjdk version "12.0.2"`, then you need to switch the default to that version. This [stackoverflow answer](https://stackoverflow.com/questions/21964709/how-to-set-or-change-the-default-java-jdk-version-on-os-x) will guide you.


  
