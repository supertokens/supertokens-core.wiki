# For Linux (for Ubuntu)
1. Download `OpenJDK 21.0.7` from [here](https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.7%2B6/OpenJDK21U-jdk_x64_linux_hotspot_21.0.7_6.tar.gz)  
  
2. Create the /usr/java directory:  
`sudo mkdir /usr/java`  
3. Navigate to the directory where the archive was downloaded and move the archive to the new directory:  
`mv OpenJDK21U-jdk_x64_linux_hotspot_21.0.7_6.tar.gz /usr/java  `  
4. Go to this directory:  
`cd /usr/java`  
5. Unpack archive:  
`sudo tar -xzvf OpenJDK21U-jdk_x64_linux_hotspot_21.0.7_6.tar.gz`
6. Rename the archive:
`mv /usr/java/jdk-21.0.7+6 /usr/java/jdk-21.0.7`
7. Set the environment variables, for this open the `/etc/profile` file and add the text mentioned below to the end of the file:  
```
JAVA_HOME=/usr/java/jdk-21.0.7
PATH=$PATH:$HOME/bin:$JAVA_HOME/bin  
export JAVA_HOME  
export JRE_HOME  
export PATH
```   
7. Check Java version:  
`java -version`  

# For Mac  
1. Download `OpenJDK 21.0.7` from [here](https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.7%2B6/OpenJDK21U-jdk_aarch64_mac_hotspot_21.0.7_6.tar.gz)  
2. Navigate to the directory where the archive was downloaded and extract the file  
`tar -xzvf OpenJDK21U-jdk_aarch64_mac_hotspot_21.0.7_6.tar.gz`  
3. Install the JDK  
`sudo mv jdk-21.0.7+6 /Library/Java/JavaVirtualMachines/`
4. Check java version:  
`java -version`
5. In case you do not see `openjdk version "21.0.7"`, then you need to switch the default to that version. This [stackoverflow answer](https://stackoverflow.com/questions/21964709/how-to-set-or-change-the-default-java-jdk-version-on-os-x) will guide you.


  
