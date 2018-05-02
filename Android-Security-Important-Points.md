https://developer.android.com/topic/security/best-practices

* Use implicit intents and non-exported content providers -- user have choice to send the data to intented application
* Apply signature-based permissions...android:protectionLevel="signature"
* Disallow access to your app's content providers --- android:exported  attribute to false
* Use WebView objects carefully
* Provide the right permissions - no unneccessary permissions
* Use intents to defer permissions -- use built-in apps for their main working
* Share data securely across apps -- content:// uri
* Store private data within internal storage --- os uninstall the internal storage files when user uninstall the application
* If your app needs to access only a specific directory within the device's external storage, you can use scoped directory access to limit your app's access to a device's external storage accordingly.
* Use SharedPreferences in private mode
* AES - symmetric algo - Advanced Encryption Standard -- 256 and 128
* RSA - asymmetric -- Rivest, Adi and Shamir -- public and private keys

Q- How would you ensure security over http connection when security is major concern?
Ans - If your app communicates with a web server that has a certificate issued by a well-known, trusted CA, the HTTPS request is very simple and safe
If your app uses new or custom CAs, you need to config the app and create trust manager using SSL... custom SSL certificate. 
..SSL provides a 256/512 bit encryption in which digital certificate is set as private and a key is set up to match it up. 