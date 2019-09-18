https://gitlab.com/yagnitechdev/so_web
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p

error :

An error occurred while installing ovirt-engine-sdk (4.3.0), and Bundler cannot continue.
<pre>
sudo apt-get --assume-yes install gcc libcurl4-openssl-dev libxml2-dev ruby ruby-dev

then run

bundle install
</pre>