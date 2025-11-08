Notes for myself.

## Smooth Release Process

This is one-time configuration process. Do it once and never bother any more.

Get your GPG key name. You have to have ```gpg``` installed, run it by executing:

```plain
$ gpg --list-secret-keys --keyid-format LONG
```

It will output with something like:

```plain
/home/user/.gnupg/secring.gpg
-------------------------------
sec   1020D/12341234 2012-07-10
uid                  User Name (whoami) <some@email.com>
ssb   1020g/99999999 2012-07-10
```

Note your ```gpg.keyname``` which is part of ```sec``` attribute (the ```12341234``` from the example above).

Now, create master Maven password by executing (change ```your.password``` to the password you are using):

```plain
mvn --encrypt-master-password <your.password>
```

This will output with something like (this is you master password, encrypted):

```plain
{pKZrbnouDLAHJZmAdMoJCFh5JPprIs95C/TJsDbUR50=}
```

You have to put it in ```~/.m2/settings-security.xml```, for the example above it should contain:

```xml
<settingsSecurity>
  <master>{pKZrbnouDLAHJZmAdMoJCFh5JPprIs95C/TJsDbUR50=}</master>
</settingsSecurity>
```

Now you can start encrypting your own passwords. Do that with your GPG password (your secret key password, not master password for Maven crypt engine).

```plain
$ mvn --encrypt-password <your.gpg.password>
```

It will again output something like:

```plain
{cpadvnkwSxwH+1HkmKm6C/zjZpGh2MFLVg7HfOARkVc=}
```

You have to put it, together with the GPG key name in ```servers``` and ```profiles``` sections of your ```~/.m2/settings.xml``` file:

```xml
<settings>
  <servers>
    <server>
      <id>12341234</id>
      <passphrase>{cpadvnkwSxwH+1HkmKm6C/zjZpGh2MFLVg7HfOARkVc=}</passphrase>
    </server>
  </servers>
  <profiles>
    <profile>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
        <gpg.keyname>12341234</gpg.keyname>
      </properties>
    </profile>
  </profiles>
</settings>
```

Put below script in your ```~/bin/mvn-release.sh``` (you can also create alias):

```plain
#!/bin/bash
mvn clean release:prepare release:perform -P release
```

Do ```chmod +x ~/bin/mvn-release.sh``` so you can run it.


From now on, whenever you need to release new version, go to the project folder where the POM file is located and execute:

```plain
$ mvn-release.sh
```

Voilla.



