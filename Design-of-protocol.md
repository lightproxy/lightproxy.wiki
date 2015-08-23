# Problems we are facing
  The firewall we are facing to is powerful and smart. They are not just simply drop your packet for no reason, but there are some unknown pattern to recognize, identify, and cut your link down. The design of the protocol is primarily aimed to avoid these patterns.

## Pattern 1. UDP
  UDP is used by many famous VPN software/protocol, such as L2TP, OpenVPN udp mode, Tinc UDP mode, AnyConnect DTLS mode. They are implemented perfectly, but they work bad on this situation. The firewall has marked UDP as dangerous, and a little much UDP traffic can cause packet drop, or even worse, an IP ban.

## Pattern 2. Bursting TCP connection request.
  Many proxy software are designed on "one-to-one" design, that is, each proxy connection request works on its own connection. Unfortunately, the firewall regard bursting TCP connection request as dangerous, which is quite common in daily use. For example, opening some site which includes typekit, jquery cdn, bootstrap cdn, google plus, facebook share, twitter tweet, and many other libraries/social platforms, will make tons of connections in nearly a moment. Such behavior is dangerous, and our design should prevent such situation.

## Pattern 3. "Self-constructed" protocol.
  This seems interesting, because we are self-constructing a protocol now. What I mean, self-constructed,  here, is design a brand new protocol from scratch. These protocols are not identified and known by GFW, and will be marked more dangerous, plus other pattern will cause your server get interrupted frequently.

# Design

## TCP Based protocol.
  Since UDP cause too much attention for us, we should design our protocol using TCP. And TCP is way easier than UDP, since it's stateful, make my life much easier.

## Multiplexed connection.
  Instead just burst tons of connection to server, we should implement a persistent connection pool to remote server, and just use them in case we need to.

## Based on famous protocol.
  Light proxy protocol is designed at the top of HTTPS protcol, and it's completely HTTPS compatible. You can even (and it's recommended to) run a real HTTPS site on it, to protect our "real" proxy traffic.

# Further question
  Problems listed below are unconfirmed, and needs further experiment to confirm. If you have any problem to ask, or any result to contribute, please feel free to open an issue.

* Should we add a small delay before sending request (~100ms), to batch several request into one request?
* Is HTTPS the best choice? What about other protocol, like SMTPS, POP3S, IMAPS and others?