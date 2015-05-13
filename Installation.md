# Ubuntu 14.04
Install `gollum` system-wide.
```bash
sudo apt-get install ruby1.9.1 ruby1.9.1-dev make zlib1g-dev libicu-dev build-essential git
sudo gem install gollum
```

# Ubuntu 15.04
Install `gollum` system-wide.
```bash
sudo apt-get install ruby ruby-dev make zlib1g-dev libicu-dev build-essential git
sudo gem install gollum
```

# CentOS 7
```bash
sudo yum group install "Development Tools"
sudo yum install ruby ruby-devel libicu libicu-devel zlib zlib-devel git
sudo gem install gollum
```

# OS X 
The following is what was necessary it get it working on at least one Snow Leopard machine.  (based on https://github.com/brianmario/charlock_holmes#homebrew )
```
brew install icu4c
gem install charlock_holmes -- --with-icu-dir=/usr/local/opt/icu4c
gem install gollum
```

On 10.10 it seems there are some additional problems installing one dependency, [nokogiri](https://github.com/sparklemotion/nokogiri). See more [here](https://github.com/sparklemotion/nokogiri/issues/1235). Working fix seems to be
```
sudo gem install nokogiri -v '1.6.6.2' -- --use-system-libraries --with-xml2-include=/usr/include/libxml2 --with-xml2-lib=/usr/lib
```