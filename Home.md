Notes for myself.

## Release Process

This is one-time configuration process. Do it once and never bother any more.

Get your GPG key name. You have to have ```gpg``` installed, run it by executing:

```plain
$ gpg --list-secret-keys
```

It will output with something like:

```plain
/home/user/.gnupg/pubring.gpg
-------------------------------
sec   dsa1234 2011-08-21 [SCA]
      12349076A498328346438FB426D8763512345123
uid           [ultimate] John Doe (johny) <johndoe@mail.com>
uid           [ultimate] John Doe (j.doe) <john.doe@company.com>
ssb   elg1024 2011-08-21 [E]
ssb   rsa2048 2011-08-21 [S]
```

Note the long part, `12349076A498328346438FB426D8763512345123` form the example above.

Put it in your ```~/.m2/settings.xml``` file:

```xml
<settings>
  <profiles>
    <profile>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
        <gpg.keyname>12349076A498328346438FB426D8763512345123</gpg.keyname>
      </properties>
    </profile>
  </profiles>
</settings>
```

A user token from Maven Central is also required.

Go to https://central.sonatype.com and login.

Go to https://central.sonatype.com/usertoken and add new token.

Token will be displayed only once, so make sure to note it (this is a pair of username + password).

Put it in your ```~/.m2/settings.xml```. The complete file should looks something like this:

```xml
<settings>
  <servers>
    <server>
      <id>sonatype-nexus-snapshots</id>
      <username>TOKEN_USER_NAME</username>
      <password>TOKEN_PASSWORD</password>
    </server>
    <server>
      <id>sonatype-nexus-staging</id>
      <username>TOKEN_USER_NAME</username>
      <password>TOKEN_PASSWORD</password>
    </server>
    <server>
      <id>central</id>
      <username>TOKEN_USER_NAME</username>
      <password>TOKEN_PASSWORD</password>
    </server>
  </servers>
  <profiles>
    <profile>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
        <gpg.keyname>12349076A498328346438FB426D8763512345123</gpg.keyname>
      </properties>
    </profile>
  </profiles>
</settings>
~              
```

Put below script in your ```~/bin/mvn-release.sh``` (you can also create alias):

```plain
#!/bin/bash
mvn release:prepare -P release && git fetch && git rebase origin/master
mvn release:perform -P release && git fetch && git rebase origin/master
```

Do ```chmod +x ~/bin/mvn-release.sh``` so you can run it.

Make sure `~/bin` is in the `$PATH`.

From now on, whenever you need to release new version, go to the project folder where the POM file is located and execute:

```plain
$ mvn-release.sh
```

Voilla.



