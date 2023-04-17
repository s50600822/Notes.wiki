### find where an exec is
```
(Get-Command SomeExec).Path
```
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

function flatten {
    param (
      [string] $Path
    )
  
    Get-ChildItem $Path -Directory | ForEach-Object {
      $ChildCount = (Get-ChildItem $_.FullName | Measure-Object).Count
      if ($ChildCount -eq 1) {
        $Child = Get-ChildItem $_.FullName
        Move-Item $Child.FullName $_.Parent.FullName
        Remove-Item $_.FullName
      }
    }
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


DNS
```
$domain = "services.gradle.org"
$ip = Resolve-DnsName $domain | Where-Object {$_.IPAddress -ne $null} | Select-Object -First 1 -ExpandProperty IPAddress
Write-Host "Resolved $domain to IP address: $ip"
```
