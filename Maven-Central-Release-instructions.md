Create ~/.m2/settings.xml with:

```xml
<settings>
  <servers>
    <server>
      <id>ossrh</id>
      <username>kostat</username>
      <password>******</password>
    </server>
  </servers>
   <profiles>
    <profile>
      <id>ossrh</id>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
        <gpg.executable>c:\Program Files (x86)\GnuPG\bin\gpg</gpg.executable>
        <gpg.passphrase>******</gpg.passphrase>
      </properties>
    </profile>
  </profiles>
</settings>
```

* Ensure existence of `C:\Users\kosta.triger\lambda` folder
* `set JAVA_HOME=c:\Program Files\Java\jdk1.8.0_91` or any other jdk1.8
* `set HOME=C:\Users\kosta.triger`
* `set MAVEN_OPTS="-DHOME=C:\Users\kosta.triger"`
* `mvn release:clean release:prepare`
* `mvn release:perform`