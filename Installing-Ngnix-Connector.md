# Steps to Set Up ModSecurity with Nginx

_**(this doc suggested for debian 12 or later please for other os checkout this:**_

_**https://github.com/owasp-modsecurity/ModSecurity/wiki/Compilation-recipes-for-v3.x#ubuntu-1804)**_

**Assuming you already have nginx installed, install Dependencies Before we start installing the connector, we need some packages. Run the following commands to install the necessary dependencies:**

```
sudo apt-get update
sudo apt-get install libnginx-mod-http-modsecurity libmodsecurity-dev libxml2-dev libpcre3-dev libyaml-dev libssl-dev libcurl4-openssl-dev build-essential
```

Install ModSecurity (Optional, if not already installed) If you haven't already installed ModSecurity itself, you can either download it from the official ModSecurity GitHub or use a package manager like apt:

```
sudo apt-get install libmodsecurity3
```

**This step assumes you’re using ModSecurity 3.x, which is the latest version. If you need to install ModSecurity 2.x, you’ll need to use older installation instructions.**

Download and Compile the ModSecurity Nginx Connector You can find the official Nginx connector on GitHub. We’ll clone the repo, compile it, and then configure Nginx.

```
cd /usr/local/src
git clone --recursive https://github.com/SpiderLabs/ModSecurity
cd ModSecurity
git checkout v3/master
git submodule update --init --recursive
```

Install the ModSecurity Nginx Connector Now, let's configure and build the Nginx connector.

```
./build.sh
```
If everything is set up correctly, it will finish with no errors.

**Configure Nginx to Use ModSecurity Once you’ve built the connector, the next step is to tell Nginx to load the ModSecurity module. Modify your Nginx configuration to include ModSecurity.**

First, ensure that the modsecurity.conf file is available and properly set up:

```
sudo cp /usr/local/src/ModSecurity/modsecurity.conf-recommended /etc/nginx/modsecurity.conf
```
Now, edit your Nginx configuration to include this file. Open your Nginx configuration file (/etc/nginx/nginx.conf) and add the following lines:

```
load_module modules/ngx_http_modsecurity_module.so;
```

# Inside the http block
modsecurity on;
modsecurity_rules_file /etc/nginx/modsecurity.conf;
Test Configuration and Restart Nginx Finally, test your Nginx configuration and restart it.

```
sudo nginx -t
sudo systemctl restart nginx
```
Check the Logs After restarting, check Nginx’s error log to confirm that ModSecurity is loading correctly.

```
tail -f /var/log/nginx/error.log
```
**If all goes well, ModSecurity should now be integrated into your Nginx server.** **_(GOOD JOB! CHEER!)_**

For testing your modsec engine(for working) you can simply simulate a attack like this and check audit log.

For example use curl in this way:
```
curl -X GET "http://<your-ip-server-or-server-name>/index.html?search=<script>alert('XSS')</script>"
```
<img test-xss.png>
Its simulate a xss attack, then you should get 403 error if you get a bad gateaway look at the tutorial again and see if you missing something, then check your modsec audit log , you should see something like this:

```
sudo tail -f /var/log/nginx/modsec_audit.log
ModSecurity: Warning. Matched "Operator `Rx' with parameter `(?i)<script[^>]*>[\s\S]*?' against variable `ARGS:search' (Value: `<script>alert('XSS')</script>' ) [file "/etc/nginx/rules/REQUEST-941-APPLICATION-ATTACK-XSS.conf"] [line "63"] [id "941110"] [rev ""] [msg "XSS Filter - Category 1: Script Tag Vector"] [data "Matched Data: <script> found within ARGS:search: <script>alert('XSS')</script>"] [severity "2"] [ver "OWASP_CRS/3.3.0"] [maturity "0"] [accuracy "0"] [tag "application-multi"] [tag "language-multi"] [tag "platform-multi"] [tag "attack-xss"] [tag "paranoia-level/1"] [tag "OWASP_CRS"] [tag "capec/1000/152/242"] [hostname "192.168.70.127"] [uri "/index.html"] [unique_id "173822231449.158936"] [ref "o0,8v23,29t:utf8toUnicode,t:urlDecodeUni,t:htmlEntityDecode,t:jsDecode,t:cssDecode,t:removeNulls"]
ModSecurity: Warning. Matched "Operator `Rx' with parameter `(?i:(?:<\w[\s\S]*[\s\/]|['\"](?:[\s\S]*[\s\/])?)(?:on(?:d(?:e(?:vice(?:(?:orienta|mo)tion|proximity|found|light)|livery(?:success|error)|activate)|r(?:ag(?:e(?:n(?:ter|d)|xit)|(?:gestur|leav)e|start|d (3146 characters omitted)' against variable `ARGS:search' (Value: `<script>alert('XSS')</script>' ) [file "/etc/nginx/rules/REQUEST-941-APPLICATION-ATTACK-XSS.conf"] [line "180"] [id "941160"] [rev ""] [msg "NoScript XSS InjectionChecker: HTML Injection"] [data "Matched Data: <script found within ARGS:search: <script>alert('XSS')</script>"] [severity "2"] [ver "OWASP_CRS/3.3.0"] [maturity "0"] [accuracy "0"] [tag "application-multi"] [tag "language-multi"] [tag "platform-multi"] [tag "attack-xss"] [tag "paranoia-level/1"] [tag "OWASP_CRS"] [tag "capec/1000/152/242"] [hostname "192.168.70.127"] [uri "/index.html"] [unique_id "173822231449.158936"] [ref "o0,7v23,29t:utf8toUnicode,t:urlDecodeUni,t:htmlEntityDecode,t:jsDecode,t:cssDecode,t:removeNulls"]
ModSecurity: Access denied with code 403 (phase 2). Matched "Operator `Ge' with parameter `5' against variable `TX:ANOMALY_SCORE' (Value: `18' ) [file "/etc/nginx/rules/REQUEST-949-BLOCKING-EVALUATION.conf"] [line "80"] [id "949110"] [rev ""] [msg "Inbound Anomaly Score Exceeded (Total Score: 18)"] [data ""] [severity "2"] [ver "OWASP_CRS/3.3.0"] [maturity "0"] [accuracy "0"] [tag "application-multi"] [tag "language-multi"] [tag "platform-multi"] [tag "attack-generic"] [hostname "192.168.70.127"] [uri "/index.html"] [unique_id "173822231449.158936"] [ref ""]

---8rqhCUOF---I--

---8rqhCUOF---J--

---8rqhCUOF---Z--

```

**As you see now ngnix working currectly its detect an xss attack. How?**

### Blocking Due to Anomaly Score:

**The request was blocked with a 403 Forbidden status because the total anomaly score exceeded the configured threshold (in this case, the score reached 18, and the threshold is 5).**

This indicates that the request was deemed highly suspicious due to the combination of XSS indicators (matched rules).

### What Is Happening:

**__ModSecurity is working as expected, blocking potential malicious input and protecting your server from the XSS attack attempt.__**
**__The access is being denied because the anomaly score triggered by the presence of the <script> tag in the search parameter exceeded the threshold.__**

