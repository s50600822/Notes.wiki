

SED find and replace
```
find . -name *.java -type f |xargs grep "import org.jetbrains.annotations.NotNull" -l|xargs sed -i -e 's/@NotNull/@Nonnull/g' 

 

find . -name *.java -type f |xargs grep -v "import javax.annotation.Nonnull" -l |xargs sed -i -e 's/import org.jetbrains.annotations.NotNull/import javax.annotation.Nonnull/g'

 

find . -name *.java|xargs grep "import javax.annotation.Nonnull;" -l | uniq -d
```