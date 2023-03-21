### powershell profile script is at
```
$PROFILE.CurrentUserAllHosts
```

### powershell function
```
function cdy {
    Set-Location "Z:\dev\code\youtube-dl\"
}
``

Set Alias
below is a bad example because the argument will not work
```
note that arg won't work
 Set-Alias -Name cdy -Value "cd Z:\dev\code\youtube-dl\"
```
Remove Alias
```
Remove-Item alias:cdy
```
