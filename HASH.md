
```
fun String.sha256(): String {
    val md = MessageDigest.getInstance("SHA-256")
    return BigInteger(1, md.digest(toByteArray())).toString(16).padStart(32, '0')
}
```


```
echo -n "s50600822@gmail.com" | shasum -a 256
```

