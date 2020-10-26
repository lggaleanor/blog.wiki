Welcome to the blog wiki!
```powershell
$services= "LoginAgent","BluePrismSASService", "Blue Prism Server"

$username = "co-adm-luisggaleano@kpmg.com"
$password = ConvertTo-SecureString "Ca6yhybipNh5%r%" -AsPlainText -Force

$credential = New-Object System.Management.Automation.PSCredential -ArgumentList ($username, $password)

for ($i = 0; $i -lt $services.Length; $i++  ){
    Stop-Service -Name $services[$i]
    Set-Service -Name $services[$i] -Credential $credential
    Start-Service -Name $services[$i]
}
```