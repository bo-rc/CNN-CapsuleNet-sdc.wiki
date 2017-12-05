## WiFi
__protect password__:
```bash
wpa_passphrase <YOUR_WIFI_SSID> <YOUR_WIFI_PASSWORD>
```

__WiFi connections__:
Add `wpa_passphrase` output to `wpa_supplicant.conf`:
```bash
sudo vi /etc/wpa_supplicant/wpa_supplicant.conf
```

## Auto connect after dropping WiFi
__autoconnect__:
1. Go to `/etc/ifplugd/action.d/` and rename the `ifupdown` file, if it isthere, to `ifupdown.original`
2. Then do: `cp /etc/wpa_supplicant/ifupdown.sh ./ifupdown`
3. Finally: `sudo reboot` 

That's all. Test this by turning off/on your AP; you should see that your Raspberry Pi properly reconnects.

# Sending RPI ip to your email
__Step 1__: create a new gmail account
This account dedicates to send RPI IP to your email address.

__Step 2__: enable gmail "less secure application" option
By default, gmail does not allow a script like below to access its service. You should enable the option on the gmail account: [gmail support](https://support.google.com/accounts/answer/6010255?hl=en)

__Step__: add scripts on RPI

* On the RPI computer, put the following script, `startup_mailer.py` on a path: `~/code/startup_mailer.py`
```python
# file starup_mailer.py
import subprocess
import smtplib
from email.mime.text import MIMEText
import datetime

def connect_type(word_list):
    """ This function takes a list of words, then, depeding which key word, returns the corresponding
    internet connection type as a string. ie) 'ethernet'.
    """
    if 'wlan0' in word_list or 'wlan1' in word_list:
        con_type = 'wifi'
    elif 'eth0' in word_list:
        con_type = 'ethernet'
    else:
        con_type = 'current'

    return con_type

# Change to your own account information
# Account Information
to = 'boliu1@illinois.edu' # Email to send to.
gmail_user = 'some_account@gmail.com' # Email to send from. (MUST BE GMAIL)
gmail_password = 'some_account's password' # Gmail password.
smtpserver = smtplib.SMTP('smtp.gmail.com', 587) # Server to use.

smtpserver.ehlo()  # Says 'hello' to the server
smtpserver.starttls()  # Start TLS encryption
smtpserver.ehlo()
smtpserver.login(gmail_user, gmail_password)  # Log in to server
today = datetime.date.today()  # Get current time/date

proc = subprocess.Popen(["/sbin/ifconfig", "wlan0"], stdout=subprocess.PIPE)
msg = proc.stdout.read()

# Sends the message
smtpserver.sendmail(gmail_user, [to], msg)
# Closes the smtp server.
smtpserver.quit()
```

* Modify the RPI autostart script (on Raspbian): `/etc/rc.local` to the following:
```bash
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

# Print the IP address
sleep 30
_IP=$(hostname -I) || true
if [ "$_IP" ]; then
  printf "My IP address is %s\n" "$_IP"
  python /home/pi/code/startup_mailer.py
fi

exit 0
```