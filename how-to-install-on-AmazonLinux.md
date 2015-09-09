## yumパッケージのインストール

```
sudo yum update -y
sudo yum install git rethinkdb httpd
```

## pythonモジュールのインストール

```
sudo pip install oauth2client
sudo pip install tweepy
sudo pip install rethinkdb
```

## ソースのダウンロード/起動

```
git clone https://github.com/y-matsuki/tweet-analysis-sample.git
cd tweet-analysis-sample/
mkdir -p data/rethink
rethinkdb --daemon --directory data/rethink
python process_stream_rethink.py > ./stream.log 2>&1 &
```

## httpd.confの設定

```
sudo vi /etc/httpd/conf.d/rethink.conf 
<VirtualHost *:80>
    ServerName domain.net

    ProxyRequests Off

    <Proxy *>
        Order deny,allow
        Allow from all
        AuthType Basic
        AuthName "Password Required"
        AuthUserFile password.file
        AuthGroupFile group.file
        Require group dbadmin
    </Proxy>

    ProxyErrorOverride On
    ProxyPass   /rethinkdb_admin/   http://localhost:8080/
    ProxyPassReverse   /rethinkdb_admin/   http://localhost:8080/

</VirtualHost>
```

## 認証用パスワードの設定

```
cd /etc/httpd/
htpasswd -c password.file yustam
echo 'dbadmin: yustam' >> group.file
```