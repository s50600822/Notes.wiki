Is good, for lot of cases but when using Spring:


Inject property:
```
@Value("${MY_NAME:s50600822}")
public final String name;
```


now you have to escape it:
```
@Value("\${MY_NAME:s50600822}")
public final String name;
```