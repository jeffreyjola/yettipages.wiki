# Requirements
Before installing the script, make sure you satisfy all of the conditions listed below. Use of an Apache server is highly recommended for this script.

PHP 8 and above.

**PDO**, **Mbstring**, **Intl**, **Fileinfo**, **OpenSSL**, **GD**, **Curl**, **Imagick**, and **Zip**.

MySQL: MySQL 5.6 and above.

Mod_rewrite on Apache.

These requirements are also stated during the script installation. 

# Captcha

We have an integrated captcha system ready for use, and all you have to do is enable it within your admin settings. To activate it, simply go to Admin > Settings > Captcha, enable the captcha feature, and set the captcha type to "default."

# Recaptcha

Visit the [reCAPTCHA admin panel](https://www.google.com/recaptcha/admin/create) and log in to your Google account. Ensure that you choose the reCAPTCHA v2 type and provide the required information in the form. Copy both the Site Key and Secret Key.

Next, access the Admin / Settings / Captcha section, activate the captcha function, and select "Google reCAPTCHA" as the captcha type. Afterward, update the reCAPTCHA fields with the Site and Secret Keys you copied.

# Cron

Normally, the script's cron jobs run silently, which means they execute with each page load. These jobs perform tasks such as checking for expired user plans and sending expiration emails.

If you want to disable the silent cron and use a dedicated cron page, follow these steps:

1. Navigate to your admin settings.

2. On the General tab, scroll down to the "Disable Silent Cron" section and turn it on.

3. You'll need to set up a cron job to access the dedicated cron page. Use the following example cron job as a reference, but remember to replace "http://pages.jeffjola.com" with your actual site address, including the protocol (either "http" or "https"):

   Example Cron Job:
   ```bash
   * * * * * curl -sS http://pages.jeffjola.com/cron
