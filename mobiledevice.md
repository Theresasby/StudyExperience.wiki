 ### installation:
 brew update
 brew install mobiledevice
### list all connected devices
mobiledevice list_devices
### get device prop
mobiledevice list_device_props -u <udid>
mobiledevice get_device_prop property_name
### get all apps of connected device
mobiledevice list_apps -u <udid>
### list specific app prop and prop value
mobiledevice list_app_props -u <udid> com.mycompany.myapp
 mobiledevice get_app_prop -u <udid> com.mycompany.myapp Path
### install an app
mobiledevice install_app -u <udid> path/to/my_application.app
### uninstall an app
 mobiledevice uninstall_app -u <udid> com.mycompany.myapp
### change tcp tunnel
mobiledevice tunnel -u <udid> 8080 80
这是一个公共命令，跟 MobileDevice Framework没有关系。为了获取标示符（e.g. com.mycompany.myapp）你可以使用如下命令，必须是一个可用的.app文件不是.ipa!)
