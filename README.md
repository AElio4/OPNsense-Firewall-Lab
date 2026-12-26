# OPNsense Firewall Lab

I put OPNsense between a small virtual network and the internet, then proved it was in control: it blocked the one destination I chose, let other traffic through, and logged what it stopped.

<img src="screenshots/01-dashboard.png" width="900">

## Why I Built This

Most home routers make the firewall decisions for you. I wanted to make them myself on a tool built for the job, somewhere I could break things without taking my home network down.

## How It Works

```
        Internet
           │
           ▼
 ┌─────────────────────┐
 │      OPNsense       │
 │ WAN: 192.168.83.134 │
 │ LAN: 192.168.168.2  │
 └─────────────────────┘
           │
           ▼
 Ubuntu client: 192.168.168.129
```

Both machines are virtual. The client sits on a private network with no route of its own to the internet, so everything it sends has to go through OPNsense. OPNsense also gives it an address and handles its DNS.

## Putting the Firewall to Work

I wrote a rule that blocks Google's public DNS server, 8.8.8.8. That's a useful thing to control on a real network, because some devices ignore the DNS server you give them and go straight to Google's. That lets them skip a filter like [my Pi-hole](https://github.com/AElio4/pihole-dns-home-lab).

<img src="screenshots/02-rule-order.png" width="800">

**The order matters.** OPNsense reads these rules from the top and acts on the first one that matches. The rule under mine allows everything, so if my block sat below it, it would never be reached.

Then I tested both sides from the client. All 39 pings to Google went unanswered. Cloudflare's 1.1.1.1 answered all 7, so I knew the rule was blocking one destination and not breaking the whole connection.

<img src="screenshots/03-blocked-and-allowed.png" width="650">

A failed ping only tells you something went wrong. The firewall log tells you why: the client's address, where it was going, and the name of the rule that stopped it.

<img src="screenshots/04-block-log.png" width="800">

## What I Learned

* **Test what should work as well as what shouldn't.** If I had only checked the blocked address, a dead connection would have looked like a working rule.
* **Rule order is part of the rule.** A correct rule in the wrong place does nothing.
* **Name rules for the person reading the log.** "Block access to Google DNS" explains itself months later.
* **One network needs one DHCP server.** VMware's built-in one was answering my client before OPNsense could, so I turned it off.

## What's Next

* Move OPNsense from a virtual machine onto its own small PC with a four-port network card.
* Split my lab into separate networks with VLANs, so a problem in one can't spread to the others.
* Send the firewall logs to my Wazuh SIEM.

## Under the Hood

OPNsense 26.1.6 and an Ubuntu client in VMware Workstation Pro on a Windows PC.
