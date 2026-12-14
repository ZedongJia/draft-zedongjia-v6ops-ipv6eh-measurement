---
title: Observations on the Reachability of IPv6 Packets with Extension Headers
abbrev: IPv6 Extension Header Reachability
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
    title: "6Travel: A Tool for Large-scale IPv6 Signal-Oriented Measurement"
    author:
      - fullname: Zedong Jia
    target: https://github.com/ZedongJia/6Travel
    date: 2026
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

This document follows up on the Internet measurements reported
in RFC 7872.  It examines how often IPv6 packets carrying different
extension headers elicited replies from the destination network
and where packets may have been dropped.  Drops in transit are of
particular interest because one forwarding restriction can affect
many downstream networks.

In 2026, measurements from three sites covered 47 header variants
on paths through 4,091 intermediate autonomous systems.  Even with
the shortest Hop-by-Hop Options header, reachability was below
35%.  For Destination Options, Routing Headers, and Authentication
Headers, reachability fell sharply as the headers grew longer.
On paths from France and the United States, a small group of large
transit providers repeatedly appeared among the possible locations
of these losses.  Controlled comparisons showed that changing an
option could restore reachability on some paths.  They also found
evidence of length limits shared by several header types.

--- middle

# Introduction

IPv6 extension headers support functions such as fragmentation
and routing {{RFC8200}}.  Use of these functions depends on both
the endpoints and the networks that forward packets between them.
For example, two hosts may exchange unfragmented packets
successfully even though a router along the path discards every
packet that carries a Fragment header.

{{RFC7872}} examined how often packets carrying IPv6 extension
headers were dropped on the Internet and where the drops occurred.
Its measurements in 2014 and 2015 covered paths to public web,
mail, and name servers.  Across the server populations tested,
reported drop rates ranged from 28% to 55% for fragmented packets.
Even with headers only eight octets long, the rates ranged from
11% to 21% for Destination Options and from 39% to 54% for
Hop-by-Hop Options.

The study also estimated what fraction of the drops occurred
outside the destination autonomous system (AS).  A destination
AS can change its own filtering policy to admit traffic to its
services.  A restriction in a transit network, however, can
prevent delivery to many destination ASes, including those that
would accept the packets.  Subsequent work described how limits
on header processing can lead to such drops {{RFC9098}} and
provided guidance on filtering in transit {{RFC9288}}.

{{RFC7872}} documented its methods so that the Internet community
could repeat the measurements over time.  This document revisits
the same questions with measurements made in 2026 and extends
the earlier work in two respects.

First, it examines the potential impact of drops in transit.
Many destinations may share a transit provider, so a high drop
rate alone says little about how many networks are involved.
The 2026 survey selected paths through a wide range of intermediate
ASes.  The analysis examines which ASes recur as possible locations
of loss and estimates how many downstream networks each may serve.

Second, it examines which characteristics of a packet affect
reachability.  The earlier tests of Hop-by-Hop Options and
Destination Options used only 8-octet headers containing padding.
The 2026 survey covers a wider range of header types and lengths.
Controlled comparisons examine how replies vary with fragmentation,
Routing Type, and the options carried in a header.  They also
examine whether different header types encounter a common length
limit on a given path.

# Measurement Overview {#survey}

The September 2026 survey used three sites, one each in China,
France, and the United States.  Each site used ICMPv6 Echo
Requests, TCP SYNs to port 22, and UDP datagrams to port 161.

For each protocol, the site first collected traceroutes without
extension headers.  Retaining up to three targets for each
distinct sequence of networks limited repeated measurements of
the same paths while preserving coverage of intermediate ASes
({{details}}).  The reference paths to the 678,865 selected
addresses traversed 4,091 intermediate ASes and reached 18,296
destination ASes.

On 24 September, each site tested the selected targets with
47 variants of IPv6 extension headers.  A variant is a particular
combination of header type, length, and field values.  A case
refers to one target tested from one site with one protocol.

To distinguish the effect of an extension header from that of
packet size, the survey included two kinds of control packets.
An ordinary packet without extension headers established baseline
reachability.  Where applicable, a second control carried extra
payload in place of the extension header so that the total packet
length was the same ({{details}}).

To assess forwarding in transit, the survey counted a reply from
any address in the destination AS as evidence that the packet
had reached that AS.  This includes ICMPv6 errors from routers
in the AS.  For each site, protocol, and variant or control,
reachability is the percentage of selected targets for which the
survey recorded such a reply.  Since the target populations and
criteria for reachability differ from those in {{RFC7872}}, the
comparisons below use the controls from the 2026 survey.

# Observations

## Header Type and Length {#reachability}

{{rates}} compares Hop-by-Hop Options (HBH) and Destination Options
(DST) at the 8-octet length used in {{RFC7872}}.  It also shows
how reachability changed as the DST header grew.  Each column
gives the range across the three sites.  The number after a probe
name gives the header length in octets or, for a control, the
number of octets added to the baseline packet.

| Probe       | ICMPv6        | TCP           | UDP           |
|:------------|:--------------|:--------------|:--------------|
| Baseline    | 96.9 to 97.3  | 92.5 to 93.6  | 93.9 to 94.8  |
| Control 8   | 96.8 to 97.2  | 92.3 to 93.4  | 93.8 to 94.6  |
| HBH 8       | 0 to 34.9     | 0 to 12.0     | 0 to 10.3     |
| DST 8       | 87.9 to 88.8  | 90.7 to 92.5  | 92.4 to 93.5  |
| DST 128     | 52.3 to 58.8  | 65.8 to 69.3  | 60.3 to 65.4  |
| DST 256     | <0.01 to 23.1 | <0.01 to 32.0 | 0 to 28.7     |
| Control 256 | 96.8 to 97.2  | 92.1 to 93.3  | 93.9 to 94.7  |
{: #rates title="Destination AS Reachability for Selected Probes (%)"}

The two 8-octet headers carried the same PadN option.  At every
site and with each protocol, DST elicited more replies from
destination ASes than HBH.  For HBH, the survey recorded no such
replies at 16 octets and only eight across all larger sizes tested.

For both DST and the Authentication Header (AH), the largest
decrease in reachability between successive sizes tested occurred
from 128 to 256 octets.  For Routing Headers with Routing Types 4
and 127, it occurred from 136 to 264 octets.  This pattern held
at all three sites for all three protocols.  The decreases ranged
from 27.4 to 74.5 percentage points.

For DST and AH of 256 octets or more and Routing Types 4 and 127
of 264 octets or more, reachability ranged from 22.8% to 35.8%
from France and the United States.  It was below 0.004% from China,
where few probes elicited replies from beyond the source AS.
Across all three sites, reachability for packets of the same
length without extension headers ranged from 91.9% to 97.2%.

## Possible Locations of Loss and Downstream Impact {#scope}

To investigate where packets might have been dropped, the analysis
focused on targets for which the controls reached the destination
AS and the probe with an extension header elicited no reply from
that AS.  Of the 28,613,631 observations meeting these conditions,
52.21% elicited no reply at all.

When the last reply is an ICMPv6 Time Exceeded message, the
responding router and its next hop are both possible locations
of loss ({{Appendix B.1 of RFC7872}}).  The present analysis
compares the last reply with traceroutes taken before and after
the survey.  Where the local sequence of networks agrees, it
uses the reply and the neighboring hops to identify candidate
ASes for the loss ({{inference}}).

For 4,515,745 observations (15.78% of the 28,613,631), the evidence
sufficed to identify candidate ASes and estimate the number of
networks each might serve in transit.  The analysis counted the
direct and indirect customer ASes of each intermediate AS.  A
source or destination AS contributed zero to this count because
it was an endpoint of the path ({{providers}}).

* At the smallest tested sizes for all headers except HBH, the
  destination AS was a candidate in 50.2% to 95.0% of observations,
  depending on the header, site, and protocol.  Taking the largest
  customer count among the candidates for each observation gave
  medians of 141 to 4,822 ASes across these groups.

* For 8-octet HBH and the longer headers listed in {{providers}},
  the sites in France and the United States yielded 952,173
  observations with customer counts.  In 523,969 (55.03%), the
  lowest customer count was at or above the median for the same
  site, protocol, and variant, and all candidates were network
  service providers.  These observations pointed to 32 distinct
  sets of candidates drawn from just 14 providers with 7,171 to
  56,627 downstream customer ASes each.

## Effects of Packet Construction {#construction}

To reproduce a loss, an operator needs to know which properties
of the packet affect forwarding.  The September survey allowed
a comparison of Routing Types at a fixed length.  Follow-up
measurements on 3 and 4 November 2026 examined fragment delivery,
the effects of individual options, and length limits common to
several header types ({{comparisons}}).

### Fragmentation

An atomic fragment has a Fragment Offset of zero and the M flag
clear {{RFC6946}}.  Its reachability ranged from 85.2% to 90.1%,
compared with 27.7% to 73.1% for an isolated first or last fragment.
In a separate test that sent both fragments, the destination AS
response rate rose from 88.9% to 95.5% as the data in the first
fragment increased from 128 to 1,280 octets.

### Routing Header

At a Routing Header length of 24 octets, packets with Routing Type 127
elicited replies from the destination AS more often than packets
with Routing Type 4 at all three sites and with all three protocols.
The difference ranged from 0.71 to 21.10 percentage points.
Type 127 was unassigned at the time of the survey {{IANA-IPv6}}.
Both probes set Segments Left to zero.  The type-specific data
also differed.

### Option Type

Changing only the Option Type in a 16-octet Hop-by-Hop Options
header had different effects on two groups of paths.  Where 8-octet
HBH had reached the destination AS, replacing PadN with an
experimental option restored replies from that AS in 59 cases.
Where 8-octet HBH had also failed, the change elicited replies
only from intermediate routers in 51 cases.  For 256-octet DST,
the destination AS remained unresponsive in 82 of 87 cases.

### Comparing Header Types at Equal Lengths {#lengths}

To narrow down the intervals observed in {{reachability}}, the
follow-up compared DST, AH, and Routing Types 4 and 127 at equal
header lengths in steps of 16 octets.  For 49 of 60 selected
targets, replies from the destination AS ceased between the same
two lengths for all four variants in all three rounds.  The
interval varied by target.  In 23 cases, all four variants elicited
such replies at 168 octets and none did at 184 octets.  The
controls of equal packet length continued to elicit replies from
the destination AS.

A limit on the inspection depth of the forwarding hardware could
explain this pattern ({{Section 6 of RFC9098}}).  At each tested
length, the upper-layer header began at the same offset in all
four variants.  Lengthening the extension header moved it farther
into the packet, while padding the control left it in place.
A router may discard a packet if a field needed for a forwarding
decision lies beyond the portion of the packet available to its
lookup engine.

# Operational Implications

{{RFC9288}} advises intermediate systems to permit packets carrying
Destination Options, AH, or any of the Routing Types tested here.
The results in {{reachability}} show why it is useful to test the
header lengths used by an application.  For HBH, {{RFC9288}}
distinguishes forwarding on the fast path from processing on the
slow path, where legacy devices may rate-limit or discard packets.

When several header types lose reachability over the same length
interval ({{lengths}}), operators can check how far the forwarding
hardware inspects each packet and whether the device is configured
to discard packets when it reaches that limit
({{Section 3.1 of RFC9288}}).  For HBH and DST, varying the Option
Type at a fixed header length can also help identify restrictions
on specific options.

A reply from an intermediate router establishes that a probe reached
that router.  A missing reply may reflect packet loss, suppression
of the reply, or loss on the return path.  Routing changes and load
balancing can also cause probes with and without extension headers
to follow different paths.  The candidate ASes indicate where to
seek corroborating evidence, such as interface counters or packet
captures.

# Security Considerations

This document reports measurements of existing forwarding behavior.
The operational considerations for filtering packets with IPv6
extension headers are discussed in {{RFC9288}}.  The results are
reported in aggregate to avoid identifying individual targets or
attributing a filtering policy to a particular network.

# IANA Considerations

This document has no IANA actions.

--- back

# Survey Details {#details}

## Target Selection

The address pool contained 89.4 million addresses from the IPv6
Hitlist {{Hitlist}} collected from January through August 2026.
Sampling up to 2,000 addresses per combination of BGP prefix and
country yielded 12,202,919 addresses.

Each site used Yarrp {{Yarrp}} to collect traceroutes without
extension headers for each protocol.  A path qualified if it included
a reply from the destination AS and at least one mapped intermediate
hop.  The survey grouped paths by the sequence of ASes and Internet
exchange points up to the first reply from the destination AS.
It omitted unmapped hops and collapsed consecutive occurrences of
the same network.  For each sequence, it retained up to three
targets, preferring paths with a higher fraction of mapped hops.
This sampling favors coverage of intermediate ASes.
The reported percentages describe the selected targets.

## Probes and Responses

The 1,270,202 cases yielded 59,699,494 observations across the
47 variants, in addition to the controls.
{{headers}} gives the smallest size in octets and the number of
sizes tested for each row.  The last column gives the range of
reachability percentages at that smallest size across the nine
combinations of site and protocol.

| Header or fragment     | Smallest size | Sizes | Range (%)    |
|:-----------------------|--------------:|------:|-------------:|
| HBH                    |            8 |     8 |  0.0 to 34.9 |
| DST                    |            8 |     8 | 87.9 to 93.5 |
| Atomic fragment        |            8 |     1 | 85.2 to 90.1 |
| First fragment only    |            8 |     1 | 37.2 to 73.1 |
| Last fragment only     |            8 |     1 | 27.7 to 58.6 |
| Routing Type 2         |           24 |     1 | 67.1 to 89.6 |
| Routing Type 4         |           24 |     6 | 64.3 to 88.5 |
| Routing Type 127       |           24 |     6 | 84.8 to 89.3 |
| Authentication Header  |           16 |     7 | 69.2 to 92.8 |
| ESP                    |           64 |     5 | 60.0 to 92.2 |
| Mobility Header        |            8 |     1 | 66.6 to 91.4 |
| Host Identity Protocol |           48 |     1 | 66.5 to 91.3 |
| Shim6                  |            8 |     1 | 66.8 to 91.0 |
{: #headers title="Survey Coverage and Reachability at the Smallest Size"}

For HBH, DST, the Authentication Header, and Encapsulating Security
Payload (ESP), successive sizes doubled up to 1,024 octets.  The
Routing Headers for Types 4 and 127 were 24, 72, 136, 264, 520,
and 1,032 octets long.  Sizes count all octets in the extension
header except for ESP, for which the table gives the nominal size.

Options headers contained zero-filled PadN options.  Routing Type 2
used a Segments Left value of one.  At 24 octets, Types 2 and 4
carried the target address, while Type 127 carried zeros.  The
Authentication Header used synthetic authentication data.  The
nominal ESP size included the upper-layer probe and opaque filler.
The corresponding control was therefore longer.  These probes
measured forwarding without establishing IPsec security associations.

The survey used 6Travel {{SixTravel}} to vary the IPv6 Hop Limit
{{RFC8200}}.  It held the Flow Label, source port or ICMPv6
identifier, and upper-layer checksum fixed within a comparison.
Starting at 30, it searched Hop Limits from 1 through 30, allowing
five seconds for a reply at each value tested.  Fragment reassembly
timeouts were excluded {{RFC4443}}.  The search stopped on a reply
other than ICMPv6 Time Exceeded in transit.  Otherwise, it recorded
the Time Exceeded reply at the highest responding Hop Limit, or
silence if no reply arrived.

The survey interleaved probes and controls, with at least one
second between probes to the same target.  A project web page
provided contact and opt-out information {{RFC9511}}.

# Estimating Where Loss May Have Occurred {#inference}

## Candidate ASes

The analysis adapted the last responding router and next-hop
heuristic in {{RFC7872}}.  It considered only cases in which the
destination AS replied to the ordinary probe and any applicable
length control.  The site collected reference paths before and after
the survey.  The earlier measurements ended 2.4 to 6.8 days before
the survey, and the later ones began 1.1 to 11.8 hours afterwards.

Addresses were mapped to ASes using a routing table from 5 September
2026.  At an Internet exchange point, an unambiguous match to a
member interface in {{PeeringDB}} took precedence.  Where only the
exchange prefix was known, both adjacent ASes were considered if
the reference paths agreed on the adjacent hops.

Both reference paths had to reach the destination AS and show a
single occurrence of the network that sent the last reply.  The
next distinct network had to be the same on both paths, with
consecutive mapped IP hops at the boundary.  These two networks
provided the initial candidates.

For an ICMPv6 error other than Time Exceeded, the analysis retained
only the responding AS when known.  For Time Exceeded, it compared
the responding address with each reference path.  If the next reply
came from the same AS, that AS alone was retained for that match,
assuming that any intervening silent hops remained in the AS.
Where the address was absent, the same reduction required both
references to place the reported Hop Limit and the next hop in that
AS, with any address matches consistent with that placement.

The analysis combined the candidates from both paths.  For an
external destination, it excluded the source AS if a probe with the
same header variant and protocol from the same site had elicited
a reply beyond that AS.  This assumes consistent source forwarding
across targets.  The destination AS remained a candidate whenever
it appeared in the resulting set.

## Downstream Customer Counts {#providers}

For an intermediate AS, the analysis counted the direct and indirect
customer ASes in its 1 September 2026 customer cone {{CAIDA}},
excluding the AS itself.  A source or destination AS contributes
zero for that path because the estimate concerns transit to other
networks.  The actual impact depends on which customer routes are
subject to the restriction.

The provider analysis in {{scope}} covered two groups of probes
from France and the United States.

* Hop-by-Hop Options of 8 octets with all three protocols.
* Destination Options and Authentication Header of 256 octets or
  more, and Routing Types 4 and 127 of 264 octets or more, with TCP
  and UDP.

The median of the lowest customer counts was computed separately
for each of the 54 combinations of site, protocol, and variant.
Including ties yielded 524,021 observations at or above the median.
In 523,969 of these, every candidate reported its type as a network
service provider in {{PeeringDB}}.  Including the source AS wherever
it had been removed, while keeping the same thresholds, reduced the
share of the 952,173 observations from 55.03% to 51.88%.

# Details of the Comparisons {#comparisons}

Each round of follow-up measurements repeated the corresponding
controls.

* **Fragments.** The last fragment carried 128 octets of data.  The
  first carried 128, 512, 1,024, or 1,280 octets, including the
  upper-layer header.  Each size had unfragmented and atomic fragment
  controls.  Of 900 cases measured three times, 2,082 of the 2,700
  measurements met the control criteria at all four sizes.

* **Routing Types.** In 1,201,707 of the 1,270,202 survey cases, both
  the baseline and the control with 24 octets of added payload
  elicited destination AS replies.  The comparison used these cases.

* **Options.** The tests used one PadN option or several shorter
  ones.  In each layout, only the Option Type changed to 0x1E
  {{RFC4727}}.  The option data remained zero-filled.  Both layouts
  gave the same outcome in both rounds for the 59 and 51 HBH cases
  in {{construction}}.

* **Lengths.** The 60 selected cases had elicited destination AS
  replies with short headers and a Time Exceeded reply from a common
  intermediate address with longer headers.  A first pass with
  Routing Type 127 identified adjacent lengths on a grid from 24
  to 264 octets in steps of 16.  Three rounds tested the four
  headers at these and neighboring lengths, with controls of the
  same total packet length.
