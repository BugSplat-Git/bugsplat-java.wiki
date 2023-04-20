Welcome to the bugsplat-java wiki!

## Prerequisites

1. Install JDK 17
2. Install mvn
3. Install gpg
4. Configure gpg key
5. Add settings.xml under C:\Users\your-username\\.m2

```xml
<settings>
  <servers>
    <server>
      <id>ossrh</id>
      <username>*******</username>
      <password>*********</password>
    </server>
  </servers>
</settings>
```