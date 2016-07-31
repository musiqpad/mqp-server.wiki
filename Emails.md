**Currently, we only support email services who support smpt, direct or xoauth. If you want to use something else, please open an issue and we might add it.**

* [direct](#Direct)
* [smtp](#smtp)
* [(X)Oauth](#xoauth)

# Direct
Although direct is the default option, we don't recommend to use it. When using direct mode, the emails are send directly by the server so they'll most likely never reach the user or end up in their spam folder.
When using direct mode, set `transport: "direct"` and `options: {}`

# Smtp
Smtp is the most popular way to send emails. A good free option would be [SparkPost](https://www.sparkpost.com/) where you get 100k emails/month.

``` js
transport: "smtp" // 'smtp', 'direct' or 'xoauth'
options: {
	service: "sparkpost"
 	auth: {
 		user: "SMTP_Injection"
  		pass: "verrylongpassword"
    }
}
```

[Here](https://github.com/nodemailer/nodemailer-wellknown#supported-services)'s a list of all included services.
> To use Gmail you may need to configure ["Allow Less Secure Apps"](https://www.google.com/settings/security/lesssecureapps) in your Gmail account unless you are using 2FA in which case you would have to create an [Application Specific](https://security.google.com/settings/security/apppasswords) password. You also may need to unlock your account with ["Allow access to your Google account"](https://accounts.google.com/DisplayUnlockCaptcha) to use SMTP.

# Xoauth
[More infos](https://github.com/nodemailer/nodemailer/blob/master/README.md#authentication)
``` js
-- XOAUTH2 --
transport: "xoauth"
options: {
	service: "gmail"
	auth: {
		xoauth: {
			user: '{username}'
			clientId: '{Client ID}'
			clientSecret: '{Client Secret}'
			refreshToken: '{refresh-token}'
			accessToken: '{cached access token}'
		}
	}
}
```