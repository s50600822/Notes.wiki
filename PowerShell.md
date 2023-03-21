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

Alias
```
## note that arg won't work
 Set-Alias -Name cdy -Value "cd Z:\dev\code\youtube-dl\"
# To remove
Remove-Item alias:cdy
```