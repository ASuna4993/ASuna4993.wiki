
# メール処理

tokenメールサーバ

```
    message = MIMEText(s)
    message["Subject"] = subject
    message["From"] = from_email
    message["To"] = to_email
    if config.IS_TEST_MODE:
        message["Cc"] = config.TEST_CC_EMAIL
    else:
        message["Cc"] = config.CC_EMAIL
    message["Bcc"] = config.BCC_EMAIL

    server = smtplib.SMTP("mxgw.token.co.jp", 25)
    server.send_message(message)
    server.quit()
```
