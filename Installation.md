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

## Using Homebrew package manager

This is based on [https://github.com/brianmario/charlock_holmes#homebrew]. Last tested on a Snow Leopard machine.

```bash
brew install icu4c
gem install charlock_holmes -- --with-icu-dir=/usr/local/opt/icu4c
gem install gollum
```

On Yosemite (10.10), there seem to be additional problems installing [nokogiri](https://github.com/sparklemotion/nokogiri) (more can be found [here](https://github.com/sparklemotion/nokogiri/issues/1235)). Working fix seems to be:

```bash
sudo gem install nokogiri -v '1.6.6.2' -- --use-system-libraries --with-xml2-include=/usr/include/libxml2 --with-xml2-lib=/usr/lib
```

## Using MacPorts package manager

```bash
# unless you're using Ruby implementation outside MacPorts, first install Ruby:
sudo port install ruby_select <ruby-portname>
# then set the installed Ruby as default (invoking `ruby ...` will then use the installed Ruby):
sudo port select --set ruby <ruby-portname>
# then install gem compilation dependency:
sudo port install icu
# and finally, install gollum:
sudo gem install gollum
```