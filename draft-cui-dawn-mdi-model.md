---
title: "Minimum Public Discovery Information: Requirements and Common Semantics"
abbrev: "Minimum Public Discovery Information"
docname: draft-cui-dawn-mdi-model-latest
category: info
ipr: trust200902
workgroup: "Discovery of Agents With Names"
keyword:
  - discovery
  - agents
  - AI agents
  - AI resources
  - named entities
  - information model
  - metadata
stand_alone: yes
pi:
  toc: "yes"
  sortrefs: "yes"
  symrefs: "yes"
author:
  - ins: Y. Cui
    name: Yong Cui
    organization: Tsinghua University
    city: Beijing
    code: "100084"
    country: China
    email: cuiyong@tsinghua.edu.cn
    uri: http://www.cuiyong.net/
  - ins: C. Du
    name: Chenguang Du
    organization: Zhongguancun Laboratory
    city: Beijing
    code: "100094"
    country: China
    email: du_chenguang@outlook.com
  - ins: K. Yao
    name: Kehan Yao
    organization: China Mobile
    country: China
    email: yaokehan@chinamobile.com
normative:
  I-D.farrel-dawn-terminology:
informative:
  DAWN-CHARTER:
    title: "Discovery of Agents With Names (dawn) Working Group Charter"
    target: https://datatracker.ietf.org/doc/charter-ietf-dawn/
    author:
      - org: IETF
    date: 2026-10
  I-D.king-dawn-requirements:
  RFC3444:
  RFC6763:
--- abstract

This document proposes a common, protocol-independent information
model of Minimum Discoverable Information (MDI) for the initial
discovery of artificial intelligence resources. MDI is the minimum
information that a client needs to find a resource and to start
interacting with it. This document defines the elements of the model
and explains which are required and when the others are needed.

--- to_be_removed_note_Discussion_Venues

Discussion of this document takes place on the
Discovery of Agents With Names Working Group mailing list (dawn@ietf.org),
which is archived at [](https://mailarchive.ietf.org/arch/browse/dawn).

Source for this draft and an issue tracker can be found at
[](https://github.com/nobrowning/draft-cui-dawn-mdi-model).

--- middle

# Introduction

Discovery enables a client to identify artificial intelligence (AI)
resources within a given scope and to determine how to reach them.
The client can then interact with a resource, retrieve its
description, or continue discovery.

The Discovery of Agents With Names (DAWN) charter {{DAWN-CHARTER}}
calls for a specification of the minimum public information needed
for initial discovery on local networks, within organizations, and
between cooperating parties. This document uses the term Minimum
Discoverable Information (MDI) as defined in
{{I-D.farrel-dawn-terminology}}. The charter allows a separate
discovery mechanism for each of these contexts. A common model of
MDI lets these mechanisms describe a resource in the same way.

This document proposes such a model. It is a protocol-independent
information model in the sense of {{RFC3444}}. It defines the
information elements of MDI and explains how to decide which of them
are required: every resource needs a Name and at least one Endpoint,
and the other elements are needed only in some situations. How a
discovery mechanism encodes and carries these elements is left to
the specification of that mechanism.

## Requirements Language

{::boilerplate bcp14-tagged}

The requirements in this document apply to specifications for
discovery mechanisms that adopt this model. They also apply to
entities that publish information or interpret discovery results
under those specifications.

# Terminology

This document refers to a discoverable entity as a resource.
The following four terms are used as defined in
{{I-D.farrel-dawn-terminology}} and are summarized here for
convenience.

Minimum Discoverable Information (MDI):
: The minimum amount of information an entity needs to provide
  to become discoverable.

Minimum Viable Dataset (MVD):
: The input a discovery mechanism needs to indicate which
  resources match a lookup.

Discovery Information:
: Information returned about matching resources. It helps the
  client decide whether interaction is possible and desirable.

Discovery Mechanism:
: A protocol, system, or method used to perform discovery.

This document also uses the following terms.

Publisher:
: The entity that makes a resource's MDI available to the
  discovery mechanism. A resource can act as its own publisher.

Client:
: The entity that issues a lookup or interprets the result.

# The MDI Model {#model}

An MDI instance describes one resource. A complete instance contains
one Name and one or more Endpoints. The Name distinguishes the
resource within a naming system, such as the DNS. Each Endpoint
gives an address and says what the client can do there.

A resource's MDI includes both the input needed to find it (the MVD)
and the information returned about it (Discovery Information).
A single lookup need not return all of a resource's MDI.

The information needed for a lookup depends on the discovery
operation. A client can look up a resource by name or discover
resources within a given scope without knowing their names in
advance.

{{fig-flow}} illustrates a lookup by name. The publisher supplies
the Name and Endpoint and can supply other elements. The client
uses the Name to obtain an Endpoint for interacting with the
resource.

~~~
+-----------+  MDI: Name, Endpoint, ...             +-----------+
| Publisher |-------------------------------------->|           |
+-----------+                                       |           |
                                                    | Discovery |
+-----------+  MVD: Name                            | mechanism |
| Client    |-------------------------------------->|           |
|           |<--------------------------------------|           |
+-----------+  Discovery Information: Endpoint, ... +-----------+
~~~
{: #fig-flow title="A lookup by name"}

In this example, the client can match the response to its lookup,
and the specification of the discovery mechanism allows the response
to omit the Name. If the response repeats the Name, the Name is part
of both the MVD and the Discovery Information.

## Information Elements {#elements}

{{tab-elements}} lists the elements of a complete MDI instance. The
Count and Status columns apply to the instance as a whole, not to
each response. A count of 1..n means one or more, and 0..n means
zero or more.

| Element | Count | Status | Use |
|---|---|---|---|
| Name | 1 | MUST | Distinguish a resource |
| Endpoint | 1..n | MUST | Enable the next step |
| Freshness | 0..1 | MAY | Give a validity period |
| Entity Type | 0..1 | MAY | Classify a resource |
| Display Name | 0..n | MAY | Help a person choose |
| Authentication Hint | 0..n | MAY | Identify a scheme |
| Stable Identifier | 0..1 | MAY | Correlate results |
| Extension | 0..n | MAY | Add a property |
{: #tab-elements title="Elements of an MDI instance"}

An MDI instance can be assembled from multiple responses. Each value
stays associated with its resource and, where applicable, its
Endpoint.
Some values need not be sent, because the specification fixes them
or lets the client derive them unambiguously. For example, in
{{fig-flow}}, the specification can fix the purpose of the returned
Endpoint, so the purpose is not sent.

Name:
: A resource can have several names, such as names in different
  domains. Each MDI instance uses one of them. In a DNS-SD mechanism,
  for example, the Name can be the Service Instance Name defined in
  {{RFC6763}}.

Endpoint:
: An Endpoint contains an address, its purpose, and one or more
  application protocols. The address can be a URI, or a host name
  and port, possibly with a path. The purpose is one of the
  following.

  * **Interaction.** The client uses one of the listed protocols to
    communicate with the resource at this address.
  * **Description retrieval.** The address refers to a description
    of the resource, such as a Capability Card
    {{I-D.farrel-dawn-terminology}}. The listed protocols are the
    ones that the resource supports, so that the client can decide
    whether to retrieve the description. The resource itself can be
    at a different address.
  * **Continued discovery.** The client uses one of the listed
    protocols to continue discovery at another service, such as a
    directory service.

: The order of Endpoints conveys no preference. An Endpoint for
  description retrieval can include a digest of the description, used
  to detect a change or to check integrity.

Freshness:
: The period during which the information is valid, given as an end
  time and optionally a start time. The discovery mechanism can
  provide a validity period instead, for example through a DNS TTL.

Entity Type:
: The kind of resource, such as an agent, an inference service, or a
  directory service.

Display Name:
: A human-readable label. A meaningful Name can serve this purpose.

Authentication Hint:
: Identifies the authentication scheme used at an Endpoint, before
  the client sends its first protected request. A hint can include a
  reference to authentication metadata and contains no credentials.

Stable Identifier:
: An identifier that lets a client recognize the same resource across
  discovery results. Within a specified scope and period, equal Stable
  Identifiers denote the same resource. A Name with the same
  guarantees can serve as a Stable Identifier.

Extension:
: An additional named property that a specification adopting this
  model defines. For example, an Extension can identify the services
  a resource offers. The specification of the discovery mechanism
  defines how a client recognizes a mandatory Extension. A client
  ignores an Extension that it does not recognize, unless it is
  mandatory. In that case, the client MUST NOT use the result or
  Endpoint that the Extension applies to.

An Authentication Hint or an Extension can include a reference. A
reference states what kind of information it points to and gives its
address. It can also include an integrity digest.

This model does not cover everything that REQ-PROP-1 of
{{I-D.king-dawn-requirements}} requires. The Endpoints carry the
reachability information and communication protocols, but Entity
Type and Authentication Hint are optional, and the services a
resource offers can be described only by an Extension. A specification that aims to meet
REQ-PROP-1 adds the missing information.

# Determining the MDI {#minimality}

The MDI of a resource is the information needed to find the resource
and to take a next step with it: to interact with it, to retrieve its
description, or to continue discovery at another service. As
{{I-D.farrel-dawn-terminology}} states, it includes two kinds of
information:

* the MVD, which the discovery mechanism needs to find the resource;
  and
* the Discovery Information, which the client needs to decide whether
  to take the next step and then to take it.
{: spacing="compact"}

Information that the client needs only after taking the next step,
such as the detailed capabilities in a description, is not part of
the MDI.

Asking of each element in {{tab-elements}} whether discovery needs it
gives the element's Status. Name and Endpoint are required in every
complete MDI instance:

* Without a Name, a lookup by name cannot match, and the client cannot
  tell results apart.
* Without an Endpoint, the client cannot take the next step.
{: spacing="compact"}

The other elements are optional, because each is needed only in some
situations. For example:

* Freshness, when the client needs to know how long the information
  is valid, and neither the discovery mechanism nor the specification
  provides this;
* Entity Type, when results can include different kinds of resources;
* Display Name, when a person chooses among results and the Names are
  not meaningful to people;
* Authentication Hint, when the client sends a protected request
  before reading a description;
* Stable Identifier, when the client recognizes the same resource
  across results and the Name does not allow this;
* Extension, when a specification needs a property that no other
  element provides.
{: spacing="compact"}

A specification can require an optional element for the operations
that need it.

# Security Considerations

This document defines an information model, not a protocol.
Protecting discovery information is the task of each discovery
mechanism: the DAWN charter {{DAWN-CHARTER}} calls for integrity, and
REQ-SEC-1 of {{I-D.king-dawn-requirements}} for verifying origin and
integrity.

A discovery result is not trusted by default. An address in an
Endpoint or a reference can lead to an unintended destination. A
Display Name can contain misleading text, or text that looks like an
instruction. An Authentication Hint can be wrong or missing.

# IANA Considerations

This document requests no IANA actions.

--- back

# Acknowledgements
{:numbered="false"}

The authors thank Lori Jakab and Sumit Ahuja for their comments on using
discovery scenarios to clarify requirements, and Adrian Farrel and Linda
Dunbar for their discussion of discovery inputs and outputs. They also
thank Aleksandr Artamokhov and Siyu Deng for comments on protocol versions,
description changes, and Entity Type, and Riccardo Di Nuzzo for reviewing
the proposed procedure.
