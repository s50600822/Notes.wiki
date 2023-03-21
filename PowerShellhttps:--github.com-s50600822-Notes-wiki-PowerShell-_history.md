### powershell profile script is at
```
$PROFILE.CurrentUserAllHosts
```

### powershell function
```
function cdy {
    Set-Location "Z:\dev\code\youtube-dl\"
}

function ydl {
  param (
    [string] $url
  )

  python3 -m youtube_dl $url
}
```

Set Alias
below is a bad example because the argument will not work
```
Set-Alias -Name cdy -Value "cd Z:\dev\code\youtube-dl\"
```
Remove Alias
```
Remove-Item alias:cdy
```
