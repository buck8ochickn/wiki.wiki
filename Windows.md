## Windows 10

### Enable and install the Ubuntu subsystem for windows.
```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```


## Windows Server 2012 x64
### Disk Cleanup on Windows Server 2012 / 2008 Without Installing Desktop Experience
```CMD
copy C:\Windows\WinSxS\amd64_microsoft-windows-cleanmgr_31bf3856ad364e35_6.2.9200.16384_none_c60dddc5e750072a{latestversion-might-be-different}\cleanmgr.exe C:\Windows\System32\
```
[http://woshub.com/disk-cleanup-on-windows-server-2012-2008-without-installing-desktop-experience/](http://woshub.com/disk-cleanup-on-windows-server-2012-2008-without-installing-desktop-experience/)