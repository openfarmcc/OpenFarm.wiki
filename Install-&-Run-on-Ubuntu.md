(For now just a copy-paste from Rory's doc)

GIT
```sudo apt-get install git```

RUBY
```sudo apt-get install ruby```

RAILS
```sudo apt-get install rails```

ELASTICSEARCH
```wget -qO - https://packages.elasticsearch.org/GPG-KEY-elasticsearch | sudo apt-key add -```

```sudo add-apt-repository "deb http://packages.elasticsearch.org/elasticsearch/1.4/debian stable main"```

```sudo apt-get update && sudo apt-get install elasticsearch```

```sudo update-rc.d elasticsearch defaults 95 10```

MONGO
```sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10

echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list

sudo apt-get update

sudo apt-get install -y mongodb-org```

OPENFARM
```
$ git clone https://github.com/openfarmcc/OpenFarm.git
$ cd OpenFarm
$ bundle install
```
# Failed: Your Ruby version is 1.9.3, but your Gemfile specified 2.1.3 
RVM
```gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3
sudo apt-get install curl
\curl -sSL https://get.rvm.io | bash -s stable
# Restart console for rvm commands to work
rvm install 2.1.3
```
ADJUST CONSOLE SETTINGS
	1.	Open console 
	2.	Select Edit -> Profile Preferences 
	3.	Select tab: Title and Command 
	4.	Check box 'Run command as a login shell' 
	5.	Restart terminal 
OPENFARM
```
cd OpenFarm
rvm --default use 2.1.3 
bundle install
```
Failed due to gem 'patron' failing
```sudo gem install patron```
Failed because cannot find libcurl
```
sudo apt-get install libcurl3 libcurl3-gnutls libcurl4-openssl-dev
sudo gem install patron
bundle install
rake db:setup
echo "ENV['SECRET_KEY_BASE'] = '$(rake secret)'" >> config/app_environment_variables.rb
START SERVER
rails s
```
Failed, cannot connect to localhost port 9200
Add environment variable for elastic search (https://github.com/openfarmcc/OpenFarm/wiki/Common-Issues#failed-to-connect-to-localhost-port-9200-connection-refused) – server still failed
START ELASTIC SEARCH
```
sudo /etc/init.d/elasticsearch start
Failed due to Java not being installed
INSTALL JAVA
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java7-installerx	

export JAVA_HOME=jdk-install-dir
export PATH=$JAVA_HOME/bin:$PATH
```
START ELASTICSEARCH
```
sudo /etc/init.d/elasticsearch start
```
START SERVER

```
rails s
# Failed - /home/roryaronson/.rvm/rubies/ruby-2.1.3/lib/ruby/site_ruby/2.1.0/rubygems/core_ext/kernel_require.rb:54:in `require': cannot load such file -- rails/cli (LoadError) 
	from /home/roryaronson/.rvm/rubies/ruby-2.1.3/lib/ruby/site_ruby/2.1.0/rubygems/core_ext/kernel_require.rb:54:in `require' 
	from /usr/bin/rails:7:in `<main>' 
```
# Try Re-bundling

```
bundle install
# Failed - Gem::RemoteFetcher::FetchError: SSL_connect SYSCALL returned=5 errno=0 state=SSLv3 read server session ticket A (https://rubygems.global.ssl.fastly.net/gems/tzinfo-0.3.41.gem) 
An error occurred while installing tzinfo (0.3.41), and Bundler cannot continue. 
Make sure that `gem install tzinfo -v '0.3.41'` succeeds before bundling. 

gem install tzinfo

bundle install
```
# Failed
```
gem install aws-sdk-v1 -v '1.55.0'
bundle install 
```
START SERVER
```
rails s
```
SUCCESS!!
```
rake db:setup
```
DONE
