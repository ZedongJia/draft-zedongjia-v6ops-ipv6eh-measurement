---
title: Observations on the Forwarding of IPv6 Packets with Extension Headers through Intermediate Autonomous Systems
abbrev: IPv6 Extension Headers in Transit
docname: draft-zedongjia-v6ops-ipv6eh-measurement-latest
date: draft-zedongjia-v6ops-ipv6eh-measurement-date
category: info
submissiontype: IETF
ipr: trust200902
v: 3
area: Operations and Management
workgroup: IPv6 Operations
keyword:
  - IPv6
  - Extension Headers
  - Reachability
  - Internet Measurement
venue:
  group: IPv6 Operations
  type: Working Group
  mail: v6ops@ietf.org
  arch: https://mailarchive.ietf.org/arch/browse/v6ops/
  github: ZedongJia/draft-zedongjia-v6ops-ipv6eh-measurement
  latest: https://zedongjia.github.io/draft-zedongjia-v6ops-ipv6eh-measurement/draft-zedongjia-v6ops-ipv6eh-measurement.html

author:
  - fullname: Lin He
    organization: Tsinghua University
    email: he-lin@tsinghua.edu.cn
  - fullname: Zedong Jia
    organization: Tsinghua University
    email: jzd25@mails.tsinghua.edu.cn
  - fullname: Le Gai
    organization: Tsinghua University
    email: gl25@mails.tsinghua.edu.cn
  - fullname: Shenglin Zhang
    organization: Nankai University
    email: zhangsl@nankai.edu.cn
  - fullname: Ying Liu
    organization: Tsinghua University
    email: liuying@cernet.edu.cn

normative:
  RFC8200:

informative:
  RFC4443:
  RFC4727:
  RFC6946:
  RFC7872:
  RFC9098:
  RFC9288:
  RFC9511:
  SixTravel:
    display: 6Travel
    title: "How IPv6 Extension Headers Behave in the Wild: Filtering, Bypass Surfaces, and Device Fingerprints"
    author:
      - fullname: Zedong Jia
      - fullname: Lin He
      - fullname: Le Gai
      - fullname: Daguo Cheng
      - fullname: Chentian Wei
      - fullname: Kun Guo
      - fullname: Chenyi Liu
      - fullname: Shenglin Zhang
      - fullname: Ying Liu
    refcontent: "Proceedings of IEEE INFOCOM 2027, Honolulu, HI, USA"
    date: 2027-05
  Yarrp:
    title: "Yarrp'ing the Internet: Randomized High-Speed Active Topology Discovery"
    author:
      - fullname: Robert Beverly
    seriesinfo:
      DOI: 10.1145/2987443.2987479
    date: 2016-11
  Hitlist:
    title: IPv6 Hitlist
    target: https://ipv6hitlist.github.io/
    date: 2026-08
    author:
      organization: IPv6 Hitlist Project
  IANA-IPv6:
    title: Internet Protocol Version 6 (IPv6) Parameters
    target: https://www.iana.org/assignments/ipv6-parameters/
    author:
      organization: IANA
  CAIDA:
    title: The CAIDA AS Relationships Dataset
    target: https://www.caida.org/catalog/datasets/as-relationships/
    date: 2026-09-01
    author:
      organization: CAIDA
  PeeringDB:
    title: PeeringDB
    target: https://www.peeringdb.com/
    date: 2026-09-05
    author:
      organization: PeeringDB

--- abstract

The handling of IPv6 extension headers by an intermediate
autonomous system can affect packet delivery to multiple
destination networks.  This document follows up on the Internet
measurements reported in RFC 7872 with measurements made in
September and November 2026.
It describes the reachability of IPv6 packets with different
extension header types, lengths, and field values.  It also
identifies possible locations of packet loss in transit and
estimates the number of downstream customer networks served by
each candidate autonomous system.

--- middle

# Introduction

IPv6 extension headers support functions such as fragmentation
and routing {{RFC8200}}.  Use of these functions across the
Internet depends in part on whether intermediate autonomous
systems (ASes) forward packets carrying the corresponding headers.

{{RFC7872}} reports measurements made in 2014 and 2015 on paths
to public web, mail, and name servers.  Packet loss was observed
for fragmented IPv6 packets and for packets carrying a Destination
Options (Dst) or Hop-by-Hop Options (HBH) header.  Some of the
drops appeared to occur outside the destination AS.  {{RFC9098}}
describes implementation constraints and operational practices
that can lead to such drops.  {{RFC9288}} provides guidance on
filtering packets at transit routers based on the IPv6 extension
headers and options they contain.

Paths to several destination ASes can traverse the same
intermediate AS.  The way that AS handles a particular extension
header can therefore affect delivery to multiple networks.  As
equipment and operational practices change, periodic measurements
can document how reachability varies with the type, length, and
contents of the extension header.

This document reports the results of a survey conducted in
September 2026 and additional measurements made in November 2026.
It describes how reachability varied with extension header type
and length ({{reachability}}) and with the values of the Routing
Type and Option Type fields ({{structure}}).  For possible drops
in transit, it identifies candidate ASes and estimates the number
of downstream customer networks each serves ({{scope}}).

# Reachability by Extension Header Type and Length {#reachability}

## Scope of the Measurements {#survey}

The September 2026 survey covered 678,865 addresses selected from
the IPv6 Hitlist {{Hitlist}}.  Traceroutes from sites in China,
France, and the United States to these addresses traversed 4,091
intermediate ASes and reached 18,296 destination ASes.  These
traceroutes used ordinary IPv6 packets, in which the upper-layer
header immediately followed the IPv6 header.

The three sites sent ICMPv6 Echo Requests, TCP segments to port 22
with the SYN flag set, and UDP datagrams to port 161.  The 47
variants tested differed in extension header type, length, or
field values.  Ordinary packets served as controls ({{details}}).
Each combination of target, site, and protocol constituted one
case.

Since the measurements concern forwarding in transit, any reply
from the destination AS counts as evidence that the probe reached
that AS.  This includes ICMPv6 errors from routers in that AS.
For each site, protocol, and variant or control, reachability is
the percentage of selected targets for which such a reply was
received.  The target populations and the criteria for reachability
differ from those in {{RFC7872}}.  The comparisons below therefore
use the 2026 controls.

## Forwarding through Intermediate Autonomous Systems

{{rates}} shows the range of reachability across the three sites
for each protocol.  The baseline is an ordinary IPv6 packet.
The number following "HBH" or "Dst" gives the header length in
octets.  For a control, the number gives the amount of payload
added to the baseline packet, in octets.  Thus, "Dst 256" and
"Control 256" have the same total length.  {{headers}} gives
the results for each header at its smallest tested size.

| Probe       | ICMPv6        | TCP           | UDP           |
|:------------|:--------------|:--------------|:--------------|
| Baseline    | 96.9 to 97.3  | 92.5 to 93.6  | 93.9 to 94.8  |
| Control 8   | 96.8 to 97.2  | 92.3 to 93.4  | 93.8 to 94.6  |
| HBH 8       | 0 to 34.9     | 0 to 12.0     | 0 to 10.3     |
| Dst 8       | 87.9 to 88.8  | 90.7 to 92.5  | 92.4 to 93.5  |
| Dst 128     | 52.3 to 58.8  | 65.8 to 69.3  | 60.3 to 65.4  |
| Dst 256     | <0.01 to 23.1 | <0.01 to 32.0 | 0 to 28.7     |
| Control 256 | 96.8 to 97.2  | 92.1 to 93.3  | 93.9 to 94.7  |
{: #rates title="Destination AS Reachability for Selected Probes (%)"}

The 8-octet HBH and Dst headers carried the same PadN option.
At every site and for each protocol, reachability was lower for
HBH (0% to 34.9%) than for Dst (87.9% to 93.5%).  For 16-octet
HBH, reachability was 0%.  Across all larger HBH sizes, the
survey recorded eight replies from destination ASes.

One possible explanation for the lower reachability of HBH is
that some legacy routers process these packets on the slow path,
where they may be rate-limited or discarded
({{Section 3.5.1.5 of RFC9288}}).

For Dst and the Authentication Header (AH), the largest decrease
in reachability between successive lengths occurred from 128 to
256 octets.  For Routing Types 4 and 127, it occurred from 136
to 264 octets.  The same pattern held for all sites and
protocols, with decreases of 27.4 to 74.5 percentage points.

For Dst and AH of 256 octets or more and Routing Types 4 and 127
of 264 octets or more, reachability was 22.8% to 35.8% from
France and the United States and below 0.004% from China.  In
China, all mapped replies to these probes came from the source
AS.  Across the three sites, reachability for ordinary packets
of the same total lengths was 91.9% to 97.2%.

## Header Lengths at Which Replies Ceased

Follow-up measurements in November 2026 compared Dst, AH, and
Routing Types 4 and 127 at the same lengths, in steps of 16
octets.

For 49 of the 60 selected targets, replies from the destination
AS ceased between the same two lengths for all four headers in
each of three rounds.  The interval varied by target.  For 23
of these targets, it was 168 to 184 octets.  Ordinary packets
of the same total lengths continued to elicit replies from the
destination AS.

A limit on the number of octets a router can inspect could
account for the common interval across header types
({{Section 6 of RFC9098}}).  {{Section 3.1 of RFC9288}} recommends
that operators be able to configure whether a router discards
packets when it reaches this limit.

## IPv6 Fragments

In the September 2026 survey, reachability ranged from 85.2% to
90.1% for atomic fragments {{RFC6946}} and from 27.7% to 73.1%
when only the first or the last fragment was sent ({{headers}}).
An atomic fragment can be processed on its own.  For a packet
sent in two fragments, the destination needs both fragments for
reassembly {{RFC8200}}.  This requirement may explain part of
the difference in reachability.

In November 2026, both fragments were sent to selected targets.
As the amount of data in the first fragment increased from 128
to 1,280 octets, the destination AS response rate rose from
88.9% to 95.5%.  This increase is consistent with checks on
fragment size.

# Extension Header Fields and Reachability {#structure}

## Routing Type

The September 2026 survey compared 24-octet Routing Headers of
Types 4 and 127.  The Segments Left field was zero in both
headers.  Type 127 was unassigned at the time of the survey
{{IANA-IPv6}}.

At each site and for each protocol, reachability was higher for
Type 127 than for Type 4.  The difference ranged from 0.71 to
21.10 percentage points.  The Type 4 header carried the
destination address, and the corresponding octets in the Type 127
header were set to zero.  The difference in reachability could
therefore reflect checks on the Routing Type field or on the
type-specific data.

## Option Type

In the September survey, increasing the length of an HBH or Dst
header also increased the amount of PadN padding.  In November
2026, follow-up measurements changed the Option Type from PadN
to the experimental value 0x1E {{RFC4727}} while keeping the
header length and option data fixed.

In two groups of cases, 16-octet HBH probes with PadN went
unanswered.  In 59 cases, replacing PadN with the experimental
option restored replies from the destination AS, which had also
replied to the 8-octet HBH probe.  In 51 others, only intermediate
routers replied to the 8-octet probe and the modified 16-octet
probe.

Of the two Option Types, only PadN identifies the zero-filled
data as padding.  Checks on the Option Type or on the amount of
padding could therefore explain the change in responses to HBH.

For 256-octet Dst, the destination AS response rate remained
zero with both Option Types in 82 of the 87 cases.

# Possible Locations of Loss and Estimated Customer Counts {#scope}

In the September 2026 survey, some probes with extension headers
went unanswered or elicited a reply from outside the destination
AS, although that AS replied to all applicable controls.
For 15.78% of these observations, the available data identified
one or more ASes where loss may have occurred (candidate ASes)
and provided an estimate of the number of downstream customer
ASes each serves ({{inference}}).

For headers other than HBH at their smallest tested sizes,
loss could have occurred in the destination AS itself in 50.2%
to 95.0% of the observations with estimates, depending on the
header, site, and protocol.  Across these groups, the median
of the largest customer count per observation ranged from 141
to 4,822 ASes.

For 8-octet HBH and selected longer headers, estimates were
available for 952,173 observations from France and the United
States.  In 55.03% of these observations, all the candidate ASes
came from a set of 14 network service providers.  The estimated
number of downstream customer ASes per provider ranged from
7,171 to 56,627.  The percentage includes only observations in
which the smallest customer count among the candidates was at
or above the median for the same header variant, site, and
protocol ({{providers}}).

A drop in a provider's network could affect delivery to several
destination ASes if their routes share the point of loss.
The customer counts indicate the potential extent of this
impact.  Interface counters or packet captures in a candidate
AS can help determine whether and where loss occurred.

# Security Considerations

This document reports measurements of existing forwarding behavior.
The operational considerations for filtering packets with IPv6
extension headers are discussed in {{RFC9288}}.  The results are
reported in aggregate to avoid identifying individual targets or
attributing packet loss to a particular network.

# IANA Considerations

This document has no IANA actions.

--- back

# Measurement Methodology {#details}

## Target Selection

From a common sample of the IPv6 Hitlist {{Hitlist}}, each
site selected targets separately for each protocol ({{selection}}).

~~~ ascii-art
IPv6 Hitlist (January to August 2026)  89.4 million addresses
   |  Up to 2,000 per BGP prefix and country
   v
Common sample                            12,202,919 addresses
   |  Up to three targets per qualifying path sequence
   v
Distinct targets                            678,865 addresses
~~~
{: #selection title="Selection of Survey Targets" artwork-align="center" tight="true"}

Each site used Yarrp {{Yarrp}} to trace paths with ordinary
probes.  A path qualified if it included a mapped intermediate
hop and a reply from the destination AS.

A path sequence lists ASes and Internet exchange points through
the first destination AS reply, omitting unmapped hops and
collapsing adjacent duplicates.  For each sequence, paths with
a larger fraction of mapped hops took precedence.  Reachability
refers to the selected targets.

## Probes and Responses

On 24 September 2026, the survey recorded 59,699,494 observations
(1,270,202 cases x 47 variants) plus controls.

{{headers}} lists the minimum header length and the number of
lengths tested for each probe.  The last column gives the range
of reachability at the minimum length across the nine combinations
of measurement site and upper-layer protocol.

Lengths include the entire header except for Encapsulating
Security Payload (ESP), for which the table gives the nominal
length.  Shim6 denotes the Level 3 Multihoming Shim Protocol
for IPv6.

| Header or Fragment     | Min (octets) | Sizes | Reachability (%) |
|:-----------------------|-------------:|------:|-----------------:|
| HBH                    |            8 |     8 |      0.0 to 34.9 |
| Dst                    |            8 |     8 |     87.9 to 93.5 |
| Atomic Fragment        |            8 |     1 |     85.2 to 90.1 |
| First Fragment Only    |            8 |     1 |     37.2 to 73.1 |
| Last Fragment Only     |            8 |     1 |     27.7 to 58.6 |
| Routing Type 2         |           24 |     1 |     67.1 to 89.6 |
| Routing Type 4         |           24 |     6 |     64.3 to 88.5 |
| Routing Type 127       |           24 |     6 |     84.8 to 89.3 |
| AH                     |           16 |     7 |     69.2 to 92.8 |
| ESP                    |           64 |     5 |     60.0 to 92.2 |
| Mobility Header        |            8 |     1 |     66.6 to 91.4 |
| Host Identity Protocol |           48 |     1 |     66.5 to 91.3 |
| Shim6                  |            8 |     1 |     66.8 to 91.0 |
{: #headers title="Extension Headers Tested and Reachability at Minimum Length"}

HBH, Dst, AH, and ESP sizes doubled up to 1,024 octets.
Routing Types 4 and 127 used lengths of 24, 72, 136, 264, 520,
and 1,032 octets.  Type 2 carried the target address with
Segments Left set to one.

HBH and Dst used zero-filled PadN options, as in {{RFC7872}}
for the 8-octet headers.  Atomic fragments had Fragment Offset
and the More Fragments flag set to zero {{RFC6946}}.  AH used
synthetic authentication data.  ESP carried the upper-layer
probe and opaque filler.

The length control replaced the extension header with extra
payload.  For ESP, this made the control longer by the size of
the upper-layer probe, already included in the nominal ESP size.

[6Travel](https://github.com/ZedongJia/6Travel) {{SixTravel}}
varied the IPv6 Hop Limit {{RFC8200}}, starting at 30 and
searching within 1 to 30.  Each comparison held the Flow Label,
source port or ICMPv6 identifier, and upper-layer checksum fixed.

The search allowed five seconds per Hop Limit and ignored
fragment reassembly timeouts {{RFC4443}}.  A reply other than
ICMPv6 Time Exceeded in transit ended the search.  Otherwise,
6Travel recorded the Time Exceeded reply at the highest
responding Hop Limit, or silence if all attempts timed out.

Probes and controls were interleaved at least one second apart
per target.  A project web page provided contact and opt-out
information {{RFC9511}}.

## Comparisons on Selected Targets

The September Routing Type comparison covered 1,201,707 cases
with destination AS replies to both the baseline and the
control with 24 octets of added payload.

The follow-up measurements on 3 and 4 November 2026 repeated
the controls in each round.

* For the length comparison, all four short headers elicited
  destination AS replies and all four long headers elicited
  Time Exceeded replies from the same intermediate address.
  A Type 127 scan from 24 to 264 octets identified adjacent
  lengths where replies changed.  All four headers were tested
  at those and neighboring lengths in steps of 16 octets.

* The last fragment carried 128 octets of data.  The first
  carried 128, 512, 1,024, or 1,280 octets including the
  upper-layer header.  Of 2,700 measurements (900 cases in
  three rounds), 2,082 met the control criteria for unfragmented
  packets and atomic fragments at all four sizes.

* Option tests used one PadN or several shorter PadN options
  with zero-filled data.  Both layouts reproduced the HBH
  results in both rounds.

# Estimating Where Loss May Have Occurred {#inference}

## Replies from Intermediate Routers {#replies}

Silence accounted for 52.21% of the 28,613,631 observations in
{{scope}}.  The probe or reply may have been lost, or a router
may have suppressed its reply.

An ICMPv6 Time Exceeded reply establishes that the probe reached
the responding router.  A probe with a larger Hop Limit may be
dropped there or at the next hop ({{Appendix B.1 of RFC7872}}).

Ordinary traceroutes supplied the reference paths.  They ended
2.4 to 6.8 days before the survey and resumed 1.1 to 11.8 hours
afterwards.  Routing changes and load balancing can lead to
different paths.

## Candidate ASes

The procedure adapts {{Appendix B of RFC7872}}.  Let X be the
network that sent the last reply and Y the next distinct network
on the reference path.  Both paths must reach the
destination AS, show X in a single sequence of mapped hops,
and agree on Y.  The last hop in X and the first in Y must
be consecutive IP hops.

The initial candidates are the ASes corresponding to X and Y.
Address mapping used the routing table of 5 September 2026.
At an Internet exchange point, an unambiguous member interface
match in {{PeeringDB}} took precedence.  With a prefix match
alone, both adjacent ASes were used if the paths agreed on
the adjacent hops.

For ICMPv6 errors other than Time Exceeded, the replying AS,
when known, is the sole candidate.

For Time Exceeded, {{matches}} illustrates two matches to the
same replying address.  Each letter denotes the AS of one IP
hop.  Brackets mark the matching hop on each reference path.

~~~ ascii-art
Reference path     AS at each hop           Candidates
Before survey      ... [X] -- X -- Y ...    {X}
After survey       ... [X] -- Y ...         {X, Y}
Union                                       {X, Y}
~~~
{: #matches title="Candidate ASes for a Time Exceeded Reply" artwork-align="center" tight="true"}

A match contributes X alone if the next responding hop is also
in X, assuming that any intervening silent hops remain in X.
Otherwise, the initial candidates remain.

For a path lacking a match, the analysis uses the probe's Hop
Limit h.  Retaining X alone requires replies from X at h and
h+1 on both paths and agreement with any address matches.

The analysis takes the union over all matches on both paths.
For targets outside the source AS, it removes that AS if a
probe from the same site with the same variant and protocol
elicited a reply beyond it.  This assumes consistent forwarding
across targets.  The destination AS is retained when present.

## Downstream Customer Counts {#providers}

An intermediate AS contributes the number of direct and indirect
customer ASes in its 1 September 2026 customer cone {{CAIDA}},
excluding itself.  The source and destination ASes contribute
zero since the estimate concerns transit.

Counts were available for every candidate in 4,515,745 of the
28,613,631 observations in {{replies}} (15.78%).  Let C be the
set of counts for one such observation.  Observations are
grouped by header variant, site, and protocol.

For each header other than HBH at its smallest tested size,
{{scope}} gives the range of group medians of max(C).

{{selection-counts}} shows the selection for 54 groups in
France and the United States.  These include 8-octet HBH with
all three protocols, and longer headers with TCP and UDP
(Dst and AH from 256 octets, Routing Types 4 and 127 from
264 octets).

~~~ ascii-art
Observations with complete counts                   952,173
  min(C) >= group median of min(C)                  524,021
    All candidates are network service providers    523,969

             Share = 523,969 / 952,173 = 55.03%
~~~
{: #selection-counts title="Selection for the Provider Analysis" artwork-align="center" tight="true"}

Network types came from {{PeeringDB}}.  The 32 distinct
candidate sets comprised 14 providers.  Restoring the excluded
source ASes while holding the thresholds fixed reduced the
share to 51.88%.
