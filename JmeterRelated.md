## Jmeter-Record Script Instructions
### Website
1.In JMeter UI opened in above steps, right click Test Plan, then Add → Threads(Users) → Thread Group
2.Right click Thread Group just added, then Add → Logic Controller → Recording Controller
3.Right click Test Plan again, and Add → Non-test elements → HTTP(s) Test Script Recorder (Take note of value in "Port" field)
4.Open browser(Firfox would be more convenient), go to Settings → General → Network Settings(at the bottom) → Manual set proxy, set host to 127.0.0.1 and port to value noted in step 3
5.Still in firefox setting page, go to privacy and security, go to Certificates(at the bottom), click See Certificates, and import certificate under jmeter /bin folder.
6.At last, click Start Record in jmeter HTTP(s) Test Script Recorder, then browser in firefox. Script should be recorded in Recording Controller.

Tip: If Recording Controller doesn't show requests, can add Listener → View Result Tree for this controller to check for issue.
### iOS
For iOS script recording, need to follow step 1-6 in Browser recording, then send the certificate file in /bin folder to iPad (ex. via email)

Download the certificate from mailbox, then go to Settings → General → Profiles & Device Management.

Click on the JMeter certificate just downloaded, and follow instructions to install it.

Then go to Settings → General → About → Certificate Trust Settings and enable full trust for the jmeter certificate.

Connect iPad to JMeter proxy server:

Make sure the computer with JMeter open is under the same network with the iPad.

For Windows, type ipconfig in command line tool to get computer's ip.

For Mac, go to Settings → Network, the ip of mac should be displayed.

On iPad go to Settings → WLAN, click information icon for the wlan, and tap on Configure Proxy.

Select Manual option and enter computer's ip and port in JMeter script recorder.

Try going to a website to check if everything is setup correctly. Request should display in JMeter recording controller.
For Android 9.0 and above, certificate installation for applications are forbidden, unless the phone has jailbreak, so won't include instruction for Android app s* cript recording here.