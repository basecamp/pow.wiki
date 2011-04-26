## DNS

Verify the resolver is registered with `scutil --dns`.

    $ scutil --dns
    ...
    resolver #9
      domain : dev
      nameserver[0] : 127.0.0.1
      port    : 20560

1. If you don't see an entry for **dev**, try touching the resolver file.

    `$ touch /etc/resolver/dev`

2. Also, try turning off and on your computer's AirPort.

## RVM

## Bundler