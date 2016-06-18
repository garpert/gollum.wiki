Download the following libraries:

1. https://github.com/nricciar/wikicloth
1. https://github.com/twitter/twitter-text
1. https://github.com/knu/ruby-unf
1. https://github.com/threedaymonk/htmlentities
1. https://github.com/nricciar/expression_parser

then ensure your ruby runtime finds them by including them in your RUBYLIB environment variable:
    
    export RUBYLIB=$RUBYLIB:/home/username/.ruby/wikicloth-master/lib
    export RUBYLIB=$RUBYLIB:/home/username/.ruby/twitter-text-master/rb/lib
    export RUBYLIB=$RUBYLIB:/home/username/.ruby/ruby-unf-master/lib
    export RUBYLIB=$RUBYLIB:/home/username/.ruby/htmlentities-master/lib
    export RUBYLIB=$RUBYLIB:/home/username/.ruby/expression_parser-master/lib