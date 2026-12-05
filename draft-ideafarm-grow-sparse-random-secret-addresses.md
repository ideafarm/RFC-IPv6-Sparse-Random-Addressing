---
title: "IPv6 Sparse Random Secret Addresses"
abbrev: "Secret Addresses"
category: info

docname: draft-ideafarm-grow-sparse-random-secret-addresses-latest
submissiontype: independent  # also: "IETF" "independent", "editorial", "IAB", or "IRTF"
number:
date:
# consensus: true
v: 3
area: "Internet"
workgroup: "Global Routing Operations Working Group"
keyword:
 - dfz
 - dfz size
 - size
 - churn
 - convergence
 - stability
 - flapping
 - ddos
 - ipv6
venue:
  group: "Global Routing Operations Working Group"
  type: "Working Group"
  mail: "grow@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/grow"
  github: "ideafarm/RFC-IPv6-Sparse-Random-Secret-Addresses"
  latest: "https://ideafarm.github.io/RFC-IPv6-Sparse-Random-Secret-Addresses/draft-ideafarm-grow-sparse-random-secret-addresses.html"

author:
 -
    fullname: Wo Of Ideafarm
    organization: IDEAFARM.COM
    email: wo.ideafarm.publication.delayed.4.yrs@ideafarm.com

normative:

informative:

...


--- abstract

The 128-bit IPv6 address space is vast.  Sparse random secret addresses can defeat Distributed Denial of Service (DDoS) attacks,
facilitate paid-access websites, and create accountability to establish the rule of law on the Internet.  Address secrecy is
achieved by embedding three time-based passwords within the advertised prefix and Interface Identifier (IID) portions.

The passwords are calculated using unique secrets provisioned to each subscriber.  Route secrecy is achieved by advertising sixteen /48 prefixes
drawn randomly from a /36 delegation, updated every 84 seconds by a single First In First Out (FIFO) add+withdraw Border Gateway
Protocol (BGP) message, creating a race that bad actors can't win.  Sparseness prevents attack packets from reaching the web servers.
Uniqueness creates accountability.  An orthogonally hardened fallback system deprives the attacker of any chance to inflict harm. This
document focuses on providing hardened web hosting, but secret addresses can be applied more generally.

All of the technology described in this document, except where marked "(future)", has been implemented in an experimental production system.


--- middle


# Target Audience, Problem, Solution

This document is written primarily for network architects deploying the Border Gateway Protocol (BGP) who
see the need to harden the global Internet against Artificial Intelligence (AI)-assisted attacks on servers, yet must ensure
that such hardening is done at a reasonable operational and capital cost and in a way that does not degrade routing stability when deployed
at scale. BGP convergence must not be destabilized, and the size of the Default Free Zone (DFZ) prefix space, along with the cost of
carrier-grade forwarding hardware and energy, must not rise unreasonably relative to the benefits gained.

The proposed solution deprives would-be attackers of both ability and incentive, and even inverts the
attacker's payoff matrix, while adding only trivial computational, memory, and bandwidth burden to the global BGP control plane.
Deterrence is achieved by combining (1) a hardened primary system, (2) an orthogonally hardened "trust circle" fallback system (future), and (3) operational and user
norms in which occasional outages reinforce collective threat awareness and galvanize defensive vigilance, further hardening the fallback system. (future)

This document proposes a mechanism for keeping addresses secret without changing the current system of decentralized routing.
This fundamental change will be opposed by entities who have a vested interest in maintaining the status quo.
As with any innovation, the proposed solution will have many diffuse beneficiaries and a small number of highly motivated opponents.
So this document is written for:

1. Any network administrator investigating why a BGP update occurs every 84 seconds for prefixes within 2602:ff03::/36.
2. Network engineers whose company would benefit from elimination of DDOS attacks.
3. Any company who would benefit from a killer app that will accelerate migration to IPv6 from IPv4.

This document is written primarily for audience (1), so begins with a detailed technical discussion.  Readers who are not familiar
with, or not presently interested in, technical detail can skip to the "Cutting the Gordian Knot: Secret Time-Based IPv6 Addresses" section.


# Global BGP Control Plane Load

The fallback system (future) does not use a BGP peer.  The primary system impacts BGP as follows.

At the beginning of each 84 second interval, the BGP speaker updates its active set of 16 distinct IPv6 /48 prefixes using a First-In,
First-Out (FIFO) sliding window.  The oldest prefix is withdrawn (MP_UNREACH_NLRI) and replaced by a newly drawn distinct advertised
prefix (MP_REACH_NLRI).

All advertised /48 prefixes are randomly drawn from currently inactive prefixes in a /36 block that is authenticated with Resource Public
Key Infrastructure (RPKI), with a single Route Origin Authorization (ROA) that specifies the /36 and authorizes prefixes up to /48.
Each prefix lives for sixteen 84 second intervals (22.4 minutes), so that in the steady state there are 16 active prefixes, with a
constant, deterministic rate of incremental BGP UPDATE churn.

The BGP update is done in a manner that ensures that there are no BGP session resets, no ROUTE-REFRESH bursts, and no re-advertisements
of the unchanged routes.  Practically every add+withdraw update will be wrapped in a single BGP update message, although these updates
will occasionally be sent as separate messages.  The rhythm of BGP updates is constant like the ticking of a clock, except that all
prefixes are withdrawn for several hours if a major volumetric attack is detected, so there is no attack or act-of-God scenario in which a
destabilizing feedback loop can arise.

Each /48 is a single-homed, unicast, non-transit leaf prefix entering the global DFZ through a single Origin ASN.
The announcement of each /48, and scheduled withdrawal 22.4 minutes later, is completely isolated to that Network Layer Reachability
Information (NLRI) and does not trigger BGP path exploration, multihomed tie-breaking, or RPKI cache churn.  Each lifecycle event incurs
only a single Adj-RIB-In, Loc-RIB, and FIB insertion and deletion across global DFZ routers, generating zero cross-prefix route recalculation,
zero inter-AS path exploration, and zero RPKI repository or RPKI-to-Router (RTR) cache churn.  Rarely, with probability 0.02% (1/4096), a newly advertised
/48 will have been withdrawn 84 seconds earlier. Under best practice Route Flap Damping (RFD) settings (RIPE-580), the probability of
suppression is astronomically small. To eliminate the need to maintain and secretly communicate state, nothing is done to prevent such collisions.

Deploying sparse random addresses in this way, with each server cluster emitting a BGP UPDATE (add+withdraw) message every 84 seconds,
would place a new processing burden on the global BGP system, but that burden is optimized to be trivial.  Further discussion is warranted.

For simplicity, this document presents the proposed solution as implemented with a single router ("channel") and a single web server.  But the experimental
production implementation uses two channels, with updates in the second channel timed 42 seconds after updates in the first channel.  This is
to give each channel's router and web server time to reconfigure themselves.  The 84 second interval was chosen to be as short as possible while
being long enough for reconfiguration to be completed reliably.  This interval length is more than double the standard 30-second eBGP Minimum
Route Advertisement Interval (MRAI) suggested in RFC 4271 (Section 9.2.1.1), preventing downstream BGP speakers from coalescing consecutive update cycles.

At scale, each channel is served by a server cluster in a single datacenter.  A minimum of two channels is required, but at scale, many channels will
be used, served at topologically dispersed datacenters.  Each channel "cluster" contains a single BGP speaker router forwarding to up to 125 web
servers over a Virtual Private Cloud (VPC) Local Area Network (LAN) within a single datacenter.


# Global Routing Degradation at Scale

To assess the potential for convergence instability, consider three scaling scenarios for finely time-synchronized Vultr-hosted peers (sharing a common
upstream transit ASN path) that attempt to emit one route addition and one withdrawal at the exact same instant every 84 seconds:

1. Single Peer (1 peer): Generates one addition and one withdrawal every 84 seconds (~0.024 prefix state changes/sec). Even on a congested
downstream router, this control-plane and FIB workload is negligible and has no practical effect on convergence.

2. Small Synchronized Cluster (100 topologically proximate peers): Generates an instantaneous microburst of 100 additions and 100 withdrawals every
84 seconds at shared downstream transit routers. Even when perfectly aligned in time, 200 simultaneous FIB state changes drain in tens of milliseconds
on modern forwarding hardware, resulting in no practical impact on convergence.

3. Large-Scale Synchronized Deployment (7,500 peers): Generates an instantaneous thundering-herd microburst of 7,500 additions and 7,500 withdrawals
(15,000 FIB mutations) at the exact same moment every 84 seconds. First, the simultaneous arrival of 7,500 BGP UPDATE packets creates an ingress CPU
and socket-scheduling spike at the provider's BGP route reflectors before NLRI attribute packing can occur on egress. Second, downstream transit routers
receive a compressed step-function burst of 15,000 IPv6 FIB insertions and deletions. On heavily loaded routers whose RIB-to-FIB programming rate is
constrained to a few thousand routes per second, draining this instantaneous backlog introduces a multi-second forwarding-plane stall that noticeably
delays convergence for concurrent, unrelated routing changes.

Mitigation Note: Staggering peer update schedules uniformly across the 84-second interval eliminates the thundering-herd microburst and converts the
workload into a steady stream (about 179 FIB updates/sec at 7,500 peers). While this raises the practical degradation threshold toward roughly 25,000 to 40,000
peers, at which point sustained RIB-to-FIB programming throughput becomes the limiting factor, large-scale deployments would require coordination with upstream transit providers.

The proposed solution has the capacity to introduce hardened web hosting at niche scale with negligible impact on BGP convergence.  Increases in the number
of subscribers to mass market levels would not impact BGP as long as capacity is added by increasing the number of web servers behind each BGP speaker router.
The experimental production implementation can scale to 125 web server pairs per router pair, with each web server pair able to handle about 500
active users.  So each cluster can service about 62,500 active subscribers.  If every one of the eight billion humans alive were to be active, say during
a global catastrophe, that would require 256,000 routers (BGP speakers).

Even if the Total Available Market (TAM) is only niche, the optimal number of channels is at least several hundred, in order to fully exploit geographic dispersion
in BGP propogation delays to harden the system against DDOS attacks and route hijacking.  In such a scenario, the "client key" program that each subscriber uses is smart enough (future)
to monitor the status of all channels and to use whichever channel is currently providing the lowest latency.

These estimates arise from the assumption that each web server can only handle 500 active subscribers, due to administration of constantly changing IPv6
addresses bound to the network interface.  Further experimentation and architectural innovation might reveal that the limit is higher, which would
proportionately reduce the number of channels (BGP speaker routers) required.

# Robustness, Attack Surface, and Blast Radius

The objective in randomizing the prefix is to exploit asymmetries that put a Distributed Denial of Service (DDoS) attacker's botnet
at a disadvantage.  In the experimental production implementation, this is done by withdrawing the eldest prefix and advertising a new prefix every 84 seconds,
with each prefix being advertised for 22.4 minutes.

Secured connections are supported by using a specially designed Domain Name System (DNS) zone server that authenticates the
server's domain without allowing peers to query it to discover the secret IPv6 addresses being used.  Would-be attackers
can discover full addresses by sniffing a subscriber's wire, and can discover prefixes by monitoring the DFZ prefix space.
During a significant attack on the primary system, all BGP routes are withdrawn, and the client programs switch to using
secret prefixes that an attacker can discover only by sniffing a subscriber's wire.  This level of address secrecy is made
possible for both the primary and the fallback systems by the use of time-based shared secrets to calculate prefixes and IID's.

The proposed solution is inherently vulnerable to forged-origin prefix hijacking, since, to avoid RPKI cache churn, a single Route Origin Authorization (ROA) is used, bound
to the /36 and authorizing up to /48.  The experimental production implementation mitigates this exposure by using Autonomous System Provider Authorizations (ASPA),
by restricting the issuance of Transport Layer Security (TLS) certificates to the dns01 method and to a particular Certificate Authority (CA),
and by using a secured custom Domain Name System (DNS) server that is coded to refuse to authenticate for any unexpected domain.
The fallback system does not use addresses in this block.  The primary system normally uses HTTPS so would detect a rogue server.
Even when the primary system is communicating in-the-clear, using "address mode" (HTTP), with a particular client key program,
that program authenticates (future) the server that it is peering with, by verifying that the server knows a time-based password used
only for that purpose.

The combination (future) of the two orthogonal systems is largely redundant, with each system, by standing ready to step in, serving
to discourage an attack on the other system.  An attacker who is able to monitor BGP knows that an expensive, vigorous attack
on advertised prefixes will merely result in clients switching to the fallback system, which can only be attacked by infiltrating
a subscriber trust-circle.  An attack on a subscriber trust circle only affects a few subscribers, and has no effect at all
when the fallback system isn't being used because the primary system is not being attacked.  The primary (BGP) system operates at
lower cost, and the fallback system delivers an inferior but adequate user experience.


# Limitations

Each subscriber's client program uses a secret IPv6 address to communicate with the web server.  Although the prefix will
likely be routable over a 22.4 minute period, the client is authorized to use that address for no more, and typically much less,
than 84 seconds.  During a carpet bombing attack on the prefix, the client might only be able to use the address for a few
seconds.  For such communication to occur at all, client and server must agree on what time it is, within a few seconds.  So the
proposed solution, and particularly the experimental production implementation, is only suitable for basic, stateless web hosting that establishes a new
connection for each request.  All applications, including those other than web hosting, must be able to accommodate frequent IPv6 address changes that
typically change predictably but can change unpredictably during an attack or otherwise.

Migration of existing content, even simple static Hypertext Markup Language (HTML) pages, is not trivial.  The HREF attribute of all anchors must
specify "[::1]", since the client key program functions as a proxy server.  The browser's "Back" and "Next" buttons are not useable, so the
content must provide "Back" and "Next" buttons.  The experimental production implementation includes a content generation system that handles
these issues and also imposes a standard, simple, mostly plain text page format.  Migration to the experimental production implementation always requires a complete
rewrite, and for the experimental production implementation, all content other than plain text must be hosted elsewhere, as a matter of policy.

Operating web servers hardened using the proposed solution will require orders of magnitude more server hardware.  With a conventional
server listening to a single, published IPv6 (or IPv4) address, either network or CPU saturation will be the bottleneck limiting the
capacity to serve pages to clients.  But with the proposed solution, each subscriber uses a unique IPv6 address to connect to the
server, so the bottleneck is the server's capacity to manage all of the addresses, each of which changes every 84 seconds.  Each address
is registered "just in time" (JIT) on the network interface, so it is the number of active subscribers, not the total number of
subscribers, that is limited.  Experience with the experimental production server suggests that each pair of web servers (one for each
channel) can handle about 500 active subscribers.  To put this into perspective, about 50 million people worldwide are actively using Facebook
at any particular time.  The proposed solution would require 200,000 web servers to handle that many subscribers.  (Meta is estimated to
be operating more than a million servers, but those servers are doing more than serving static, text-only web pages.)

The limit of 500 active subscribers applies only to the pair of web servers needed to serve two channels.  An indefinite number of pairs
of web servers can be behind the single pair of routers for the two channels, determined by the number of Virtual Private Servers (VPS) available within a datacenter
that can be attached to a single pair of VPC.  For the experimental production implementation, the limit is 125 web servers per channel.


# Export Restrictions ; Military, Dual-use, and Critical Infrastructure Applications

The original published draft of this document (https://datatracker.ietf.org/doc/html/draft-ideafarm-ipv6-sparse-random-addressing-00) placed
"IPv6 Sparse Random Addressing" into the public domain on January 16, 2026.
The experimental production implementation is protected by trade secret law.  That implementation uses a custom C++ programming environment
that is also a trade secret.  Neither this document nor any of the trade secret software uses technology that is subject to
Export Administration Regulations (EAR). (US 15 eCFR 734.7-8, 15 eCFR Part 774)

IPv6 Sparse Random Secret Addresses is dual-use technology with military and critical infrastructure applications.
The experimental production implementation will not, at least initially, be suitable for high-stakes applications, including applications
for which a processing failure could lead to loss of life or property.

The author personally developed the concepts presented in this document, as well as every one of the 1/2 million lines of trade secret
code, and this was done solely at own expense over a 35 year period.


# Likely Number of Implementations (Web Hosting providers) and TAM

The experimental production implementation of the proposed solution uses twelve inexpensive VPS and a single /36 address block for the primary system, including
order fulfillment.  If
IPv6 Sparse Random Secret Addresses is deployed at scale globally, this will likely be done, not by individual content
creators who would each need a /36 block, but by suppliers in a competitive market for such hosting services.  The system is far more complex than
just spinning up a web server, and there are significant economies of scale, driven primarily by attack mitigation:
First, the need to stay one step ahead of AI-driven attack technology is a fixed expense.  Second, for given mitigation
technology, scaling up the number of server clusters (channels) makes the entire system more robust against attacks of a given
intensity.  Early entrants, such as the experimental production implementation, will initially have a competitive advantage, but eventually the
market will be dominated by whoever best delivers the features that users demand, because the economies of scale are
not so great as to preserve a large supplier with an inferior product.

If so, then implementing the proposed solution at scale globally will not result in a cottage industry of a hundred thousand
suppliers, each using a /36 block.  A beefed up scaling of the experimental production implementation, using its single /36 block, could single-handedly host a web site for each of
the eight billion people alive on the planet, and also have every one of them as a subscriber.  For address exhaustion and DFZ growth planning
purposes, it might be reasonable to estimate that there won't be more than, say, 100 web hosting suppliers, each using a /36 block,
competing with each other to deliver a better product than what the experimental production implementation delivers.

Implementations of the proposed solution must offer compelling content to overcome significant friction to attract
paying subscribers.  Consumers of the conventional World Wide Web (WWW) expect to access content anonymously, without
paying any money and without installing or using any software other than a browser.  The proposed solution presents
an entirely different user experience characterized by accountability and trust.  For access, each user must
purchase a subscription and must use a "key program" that is customized with provisioned credentials.  (Customization introduces
additional friction because custom executables cannot accumulate hash-based reputation, but this can be mitigated with domain-based
reputation and accountability.)  Before being allowed
to purchase a subscription, each person must present an identification document to, and be video recorded by, a payment
processor's automated identity and liveness verification system.  Each accepted subscriber has a verified legal identity and
is subject to civil and criminal jurisdiction, and must also establish trustworthiness by participating in a small trust-circle group of
subscribers.

But once granted access and accepted as trustworthy, subscribers enjoy a social experience that is quite
unlike anything possible on the conventional, unauthenticated, open-access WWW.  Such a, "you get what you pay for", proposition
must overcome the current, "I want it to be free and I don't mind being brainwashed with advertising", youth culture.
So the proposed solution isn't going to take the world by storm overnight.


# Cutting the Gordian Knot: Secret Time-Based IPv6 Addresses

The IPv6 address space is vast.  For example, it contains 68 billion prefixes that are 36 bits long,
so every human being alive today could be given a /36 prefix for exclusive use for life,
and this policy could continue indefinitely without ever consuming more than a small fraction of
the available address space.  Yet all of the Tier-1 networking providers and all of the Regional Internet
Registries still operate as if addresses are scarce and that each device should only have a single, unchanging,
published, address.  For example, ARIN's IPv6 block assignment policy requires that an
applicant must have multiple physical locations to obtain a prefix shorter than the minimum prefix length
(48 bits) that is globally routable, and that the length of the prefix granted will depend upon the
number of physical locations such that each location is only given a single routable prefix.  The
policy neither contemplates nor provides for using the vast IPv6 address space in any manner other
than the way that IPv4 addresses have been used for a half century, one unchanging public address
per device.

The vastness of the IPv6 address space makes possible the use of secret addresses, and BGP propagation delay
combined with time-based secrets that both client and server know, but that attackers do not know, make
possible temporary secrecy even of routable prefixes.  This secrecy cuts the Gordian Knot of how to enable
decentralized, in-the-clear routing of a packet from a sender to a recipient without exposing the recipient's
address or prefix to attack.

This document proposes that portions of an IPv6 address be used as time-based passwords.  Time-based passwords have
become widely used to provide "two factor authentication" when a user logs into a website.  In that application,
brute force password attacks are prevented by requiring that the
user also enter a time-based password that is calculated using the current time and a secret that
only he and the web server knows.  Current practice allocates 64 bits for the Interface Identifier (IID) portion of
an IPv6 address, which is vast relative to the number of distinct values needed to identify each
host on a physical link of any conceivable size.  By using some (or all) of those bits as a time-based
password, attack packets can be prevented, by sparseness, from reaching those servers.

For such a scheme to work, a would-be attacker must not be able to discover the secret.  A simple
way to prevent this is to give a unique secret to each paid subscriber, which requires that the
server accepts packets from many IPv6 addresses, one for each subscriber.  An attacker can purchase
a subscription and use a tool like Wireshark to see the current IPv6 address that gives him access
to the server, but if he uses that information to attack the server, the IPv6 addresses that the
attack uses will reveal the subscriber's identity.

A similar approach can be used to secure upstream routers from a flooding attack.  A well funded and
motivated attacker might use a botnet to flood the /48 prefix with randomly addressed packets, not
to reach the web server, but to get the upstream ISP to nullroute the entire prefix.  Randomizing a
portion of the /48 prefix can mitigate and, in some scenarios, entirely quash such an attack.

To protect web servers from neighbor discovery floods, routers drop all packets not addressed
to secret allowlisted /96 prefixes.  To protect routers from hypervolumetric carpet bombing attacks, the globally routable /48 prefix is also
randomized and changed every 84 seconds, in order to exploit BGP route propagation delay to create a race
condition that favors client peers and handicaps attackers.  (By the time that a malicious botnet can target
the newly announced prefix and ramp up volume, the system is no longer using that prefix.)  To eliminate any
incentive for bad actors to attack, the system is designed to detect any significant attack within seconds,
to immediately withdraw all /48 prefixes for several hours, and to fall back to an alternative system that
provides reduced but adequate functionality.


# Address Exhaustion and Expansion of the DFZ Prefix Space

Using the vast IPv6 address space in this way consumes orders of magnitude more addresses, so such
applications revive address exhaustion concerns.  Fortunately, these concerns are mitigated by two
facts.  First, the space is so vast that, even with current routing practice, every person on the
planet can be given a /36 prefix for exclusive use, and each such block contains 4096 routable
blocks (blocks that use a 48 bit prefix), since 12 bits are available for randomizing
the prefix.  Second, the Regional Internet Registries (RIR)'s can reserve a portion of the address space for sparse random
addresses in a way that permits routers to enforce a requirement that routes in that space are
sparse.  This would enable routers to treat much longer prefixes as globally routable in that
space.  (In that space, the number of routes in the DFZ prefix space would be constrained by
enforced sparseness rather than prefix length.)  It might take several years for such prefixes
to become reliably routable, but after that transition, sparse random addresses would no longer
require prefixes shorter than /48.  So sparse random addresses would not, long term, create an
address exhaustion concern.

Explosive growth of the DFZ prefix space, not address exhaustion, will likely be what constrains
use of the vast IPv6 address space.  Even if prefixes longer than 48 bits are dropped, that leaves up
to 281 trillion prefixes requiring global routability.  Sparse random addresses do not necessarily
increase the number of prefixes advertised, but an implementation that uses secret prefixes will, because multiple prefixes must
be advertised and rotated, which will increase the number of prefixes in the DFZ prefix space.


# A New Opportunity and Cost/Benefit Decision

The proposed solution defeats Distributed Denial of Service (DDoS) attacks, facilitates paid-access websites,
and creates accountability to establish the rule of law on the Internet.

If these benefits are viewed as significant, the Internet community can then discuss what level of incremental
processing cost it is willing to bear, in the form of more expensive routers and higher energy consumption, to
obtain those benefits.

Sparse Random Secret Addresses, which can only be done with IPv6, is the "killer app" that will drive universal migration to IPv6.
This is not because we will run out of IPv4 addresses.  It is because we will run out of patience.  Our decentralized
routing scheme emerged at a time when the early Internet served closely knit, collegial academics and researchers.
Today's global Internet is not a place of collegiality and kumbaya brotherhood; it is a literal battlefield
where non-kinetic, and potentially kinetic, force is used destructively by private persons, territorial nations,
and other organizations to attack adversaries, establish dominion, and commit crime.  The fatal defect in
today's routing scheme, as it was originally conceived, is that every host was envisioned as having a single, publicly
known address, to which anyone else could send packets.  Today, to deal with bad actors, we have Network Address Translation (NAT),
scrubbing farms, browser validation page loading delays, and other Rube Goldberg contraptions, and network specialists debate how emerging AI technology will change
the balance of power between the firefighters and the arsonists.  The fundamental problem is that addresses are not secret,
so anyone on the planet can, at trivial cost, send a deluge of nastygrams to anyone else.  With Sparse Random
Addresses, which can only be done with IPv6, addresses can be secret, the Gordian-Knot is cut, and the problem
is solved.


# Security Considerations

No scenario has been identified in which the use of secret IPv6 addresses creates an attack surface, or
reduces the effectiveness of current mitigation technologies, for existing technologies.  Discussion is warranted.

If adoption of the proposed solution is widespread and successful in hardening web hosting providers, there
will be a "creative response".  Bad actors won't willingly be put out of business, and government bad actors
won't abandon their geopolitical objectives.  Scrubbing services providers will also resist adoption of
this technology to preserve TAM.  So adoption of sparse secret
address technology will likely encourage investment in development of new nefarious technologies to target
intended victim entities in new ways, and pressure will be applied to RIR's and to other
choke points /power centers in the Internet community to derail adoption of Sparse Random Secret Addresses.  If adoption
of the proposed solution has the effect of driving adoption of IPv6, entities who have a vested interest
in preserving the IPv4+IPv6 status quo, including consulting networking specialists, will join those who
have a vested interest in the current lawlessness to oppose change.

Securing the Internet against emerging AI-enhanced threats will require "one for all, all for one" community
thinking.  The most effective way to secure any component of the Internet is to just turn it off, but, of
course, that doesn't optimize the big picture.  The use of sparse random secret IPv6 addresses is a novel
idea, and network engineers exhausted from continually "fighting fires" to keep their little pieces of the
current Internet running might not have the capacity for caring about the big picture.  But, as any firefighter
will tell you, extinguishing a fire requires big picture thinking.  In the big picture, establishing
accountability and the rule of law within the global Internet will rid us all of the arsonists who keep
us so busy, and IPv6 Sparse Random Secret Addresses will do that.  If in the big picture the benefits outweigh
the costs, then it would be "penny wise and pound foolish" to fail to make the necessary accommodations.


# Enforcement of Sparseness

Reserving a block of addresses for IPv6 Sparse Random Secret Addresses would enable the global routing
of prefixes longer than /48 while continuing to constrain growth of the DFZ prefix space.  Sparseness
MUST be enforced, but MUST NOT be enforced in hardware since (1) enforcement can be done administratively,
and (2) any real-time, algorithmic enforcement would defeat the purpose of sparseness by enabling a bad
actor to calculate which addresses are not available for use.
.
When a Regional Internet Registry (RIR) delegates a block within the space reserved for sparse addresses,
anyone can monitor its footprint in the DFZ and report abuse.  Abuse can be defined as use of more than X
percent of the addresses in the delegation; there is no need to enforce pattern regularity.  There is also
no need to enforse sparseness in real time as long as there is a penalty for abuse, such as loss of the
delegation.  This warrants further discussion.

Arguendo, consider one simple algorithm for enforcing sparseness in hardware in real-time.
Hardware globally routes a prefix of any length but requires each prefix to be nibble-wise unique, byte-wise unique, or word-wise unique.  For example, if
the prefix

    1111:2222:3333:4444:5555:6666:7777::/112

is advertised, then nibble-wise uniqueness would bar advertisement of any other prefix beginning with

    1111:2222:3333:4444:5555:6666:777::/108

and byte-wise uniqueness would bar advertisement of any other prefix beginning with

    1111:2222:3333:4444:5555:6666:77::/104

and word-wise uniqueness would bar advertisement of any other prefix beginning with

    1111:2222:3333:4444:5555:6666::/96

Hardware allows any address X to be routable, but for each address X that is routable, N easily identifiable addresses
nearby become unroutable, where "nearby" means within the same
delegation block.  The algorithm is implemented using modulo arithmetic.

The problem with limiting DFZ prefix space in this way is that if a router can calculate it, so can a bad actor.

There is no benefit from reserving a block for sparse secret addresses unless longer addresses are given global routability
within that block, and this SHOULD NOT be done without enforcing sparseness in some standard way and MUST NOT be done in
a way that enables the calculation of deactivated addresses in real time.  For these reasons, sparseness MUST BE enforced
administratively, and SHOULD BE enforced by imposing a limit of X percent of the delegated block, calculated as an average
over samples taken over a long period, such as a month.  Further discussion is warranted, including the identification
of other administrative methods for constraining DFZ space growth in the reserved block.


# IANA Considerations

This document proposes that a /16 block be reserved for sparse random addresses:

Block: 2003::/16
Name: Sparse Random Secret Addresses
RFC: [This document]
Allocation Date: [TBD]
Termination Date: N/A
Source: TRUE
Destination: TRUE
Forwardable: TRUE
Globally Reachable: TRUE
Reserved-by-Protocol: TRUE

Required IP compliant processing:  External BGP peers SHALL NOT drop routes for prefixes within this
block based upon prefix lengths from /0 through /128.  To limit the number of DFZ prefix space
entries for destinations in this block, routers SHALL enforce sparseness, using any of the
administrative methods specified in this document.


# Conventions and Definitions

{::boilerplate bcp14-tagged}



--- back

# Acknowledgments
{:numbered="false"}

The Google Gemini 4 Hydrogen Large Language Model (LLM) was used for research and to generate portions
of the text.  All claims regarding networking hardware capabilities originated from LLM assessments
rather than from personal research or expertise.

Thanks to the ARIN Regional Internet Registry for providing the IPv6 /36 block
used in the experimental production implementation of IPv6 Sparse Random Secret Addresses.

This document was formatted and uploaded to the IETF Datatracker database using the wonderful automation
tool created by Martin Thomson, available at https://github.com/martinthomson/internet-draft-template .
