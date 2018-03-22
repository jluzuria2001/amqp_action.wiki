Set up RabbitMQ broker
----------------------

Before you can build your messaging application, you need to set up the server
that will handle receiving and sending messages.

-   RabbitMQ server (the server is freely available
    at <http://www.rabbitmq.com/download.html>) and it requires download and
    install Erlang:

    -   [OTP 20.2 Windows 64-bit Binary
        File ](http://erlang.org/download/otp_win64_20.2.exe)(99062668)

After installation, verify that the Windows Service - RabbitMQ has been
installed.

![](media/020ca9869ef3a05aee306afa6151009b.png)

The server can be launch with default settings after the configuration of the
PATH in the environment variables.

![](media/747134cc9210d40c74c9d65b00277e27.png)

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
rabbitmq-server
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You should see something like this:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
RabbitMQ 3.1.3. Copyright (C) 2007-2013 VMware, Inc.

## ##          Licensed under the MPL. See http://www.rabbitmq.com/
## ##
##########     Logs: /usr/local/var/log/rabbitmq/rabbit\@localhost.log
####  ####           /usr/local/var/log/rabbitmq/rabbit\@localhost-sasl.log
##########

Starting broker... completed with 6 plugins.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Tests
-----

Show the list of running ports, look for 5672

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
netstat -an
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
