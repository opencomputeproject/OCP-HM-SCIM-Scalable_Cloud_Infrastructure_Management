---
title: Telemetry Base Architecture
project: Hardware Management
version: DRAFT
type: [Base]
authors: [Jim Harford]
bibliography: spec_template_ref.yaml
License: 
supersedes: Version aa
status: draft
released: false
class: specification
date: 2026-11-20
paragraph_numbering: no
header-includes: |
  \newenvironment{smallcode}{\begin{footnotesize}}{\end{footnotesize}}
...  


\tableofcontents

\listoffigures

\listoftables

---

**Revision History**

| Revision | Date       | Author(s)    | Description                     |
| :---     | :---       | :---         | :---                            |
| WIP      | 2026/12/18 | Jim Harford  | Under HEAVY construction        |

---  

```{=latex}
\linenumbers
```   


# Acknowledgements

The authors of this specification would like to acknowledge the following contributors:  

**Instruction:** add in contributors. this could be a detailed list or a more high level statement if the list is extensive.*

---  

# Copyright / Trademark  
Names and brands mentioned may be claimed as trademarks by their respective owners.  

**Instruction:** Use this section to acknowledge all trademarks applicable. list all applicable trademarks and copyrights explicitly* 

Materials utilized in this specification carry the following copyright:  

**Instruction:** Use this section to document the copyrights of of any third-party material utilized.* 

---

# Compliance with OCP Tenets

## Openness

## Efficiency

## Impact

## Scale

## Sustainability

---

# Introduction

## Purpose of the Document

## Scope

## Audience

## Conventions
The key words shall (shall, SHALL, shall not, SHALL NOT), Should (should, SHOULD, should not, SHOULD NOT), and may (may, MAY) are to be interpreted as described. 

- Shall = requirement
Requirements are mandatory, must be done
Including the word “not” (as in shall not) specifies a mandatory prohibition, meaning the requirement explicitly forbids the action.

- Should = recommendation
Recommendations are optional yet indicate a preferred direction if implemented
Including the word “not” (as in should not) indicates a strong recommendation against performing an action

- May = allowable
Indicates flexibility of choice (option) with no implied preference.

<!-- option to reference one of the standard bodies definition. there are generally more detailed which may not be necessary -->

---

# Overview

## Description

## Goals, Vision, Objectives

## User Requirements/User Stories

## Top-Level Architecture

The system is composed of logical building blocks, called nodes in this architecture.  There are 
five types of nodes, which cooperate to convey telemetry information from original data sources 
across the data center network to the ultimate consumers of that information.

*	A Leaf Node contains meters, which observe various aspects of interest, and then emits those 
observations across the data center network.  For example, aspects of interest could include 
temperature, power consumption, number of bytes transmitted, number of packet receive errors, 
CPU idleness; all kinds of metrics needed to properly manage data center equipment.

*	An Aggregation Node is an intermediate node that aggregates multiple telemetry streams received 
into a smaller number of output telemetry streams.

*	A Filtering Node is an intermediate node that removes certain information from telemetry streams, 
to prevent sensitive information from propagating.

*	A Reporting Node is an endpoint that stores and reports telemetry information of interest to 
authorized personnel and systems.

*	A Control Node coordinates the flow of telemetry information from Leaf Nodes towards Reporting Nodes.

The two figures below illustrate how the different types of nodes cooperate to convey telemetry 
information across the data center network.  In these figures, a circle labeled "L" is a Leaf 
Node, "A" is an Aggregation Node, "F" is a Filtering Node, "R" is a Reporting Node, and "C" is 
a Control Node.  The green arrows illustrate the flow of telemetry data between the nodes, as 
data journeys through the network from Leaf Nodes towards Reporting Nodes in this very simple 
example topology.

<figure id=stream-data-paths>
    <img src="./images/stream_paths.jpg">
    <figcaption><center>Figure 1: Example of Telemetry Stream Data Paths</center></figcaption>
</figure>

On the right side of [Figure 1](#stream-data-paths) there are 2 different Reporting Nodes, one for network 
operators, and the other for network partners.  These partners could be data center customers, 
equipment suppliers, or other organizations with which the data center has some business relationship.  
The network operators (at top right) have full access to the telemetry data, but network partners 
(at bottom right) likely have access restrictions to prevent them from viewing sensitive information.  
Network partners view telemetry data after it has passed through a Filtering Node, where such sensitive 
information is removed.

In the above figure, an Aggregation Node is combining some information from 3 different Leaf Nodes, 
resulting in a stream of information to a Reporting Node.  The Aggregation node is likely performing 
reduction operations on the data, such as computing the average, minimum, and/or maximum of some 
metric across the different Leaf Nodes.  In contrast, there is some telemetry data that flows 
directly from a Leaf Node to a Reporting Node, represented by the top green arrow.

Regarding the scaling of topology, the architecture places no restrictions on the arrangement of 
Aggregation Nodes and Filtering Nodes within the end-to-end path.  Both types of nodes are optional, 
and the order in which one or more of them might be encountered along the path is determined by 
data center architects.  In other words, there could be an arbitrarily complex hierarchy of 
aggregation and filtering nodes used to manage a large data center.

Note that telemetry data does not flow through the Control Node.  Instead, it's function is 
illustrated in the next figure.

<figure id=stream-control-paths>
    <img src="./images/stream_setup.jpg">
    <figcaption><center>Figure 2: Example of Telemetry Stream Control Paths</center></figcaption>
</figure>

A Control Node is responsible to setup a stream of telemetry data between a sender and receiver of 
that data.  This includes discovery of other types of nodes, negotiation of stream parameters, 
starting stream data, stopping stream data, and eventual tear-down of the stream.

A stream is a dynamically specified set of meter observations that are periodically reported together.  
Each green arrow in [Figure 1](#stream-data-paths) represents a unique stream.  In [Figure 2](#stream-control-paths), the gold arrows represent 
communication between a Control Node and the other types of nodes, in order to dynamically setup streams.
In the narrow context of telemetry data, a stream is analogous the networking community's concept of 
the Data Plane, and the setup & teardown of those streams as the Control Plane.

---

# Flows Among Nodes

## Basic Flows

### Pushing Metrics

We first look at a push style of communication, where the sending node periodically determines that it 
is time to emit sensor data towards the receiving node.

<figure id=pushing-metrics>
    <img src="./images/pushing_metrics.png">
    <figcaption><center>Figure 3: Pushing Metrics</center></figcaption>
</figure>

Before any metrics are transmitted, the Control Node negotiates stream parameters with both the receiver 
and sender.  Then the Control Node sends a "start" signal to both the receiver and sender.

After this, the sender can begin sending packets containing various metrics to the receiver.  
The selected metrics, their order, and the frequency of packets were specified in the stream setup 
procedures.  In addition, at any time the sender could convey notification of carefully defined events, 
which I will discuss later.

When the Control Node determines that a previously setup stream is no longer necessary, the Control 
Node sends a "stop" signal to both the sender and receiver, followed by a "tear-down" signal to both 
the sender and receiver.

### Pulling Metrics

We think that push frameworks are more efficient and scalable than pull frameworks; however, we 
recognize that some data center operators will continue to use pull-style for legacy reasons.  
With a pull style of communication, the receiving node periodically determines that it is time to 
request the sender to emit recent sensor data towards the receiving node.

<figure id=pulling-metrics>
    <img src="./images/pulling_metrics.png">
    <figcaption><center>Figure 4: Pulling Metrics</center></figcaption>
</figure>

The setup and starting of streams in a pull framework is almost identical to its push-style counterpart.

After the stream is started, the receiver can begin soliciting metrics from the sender.  Just like push 
style, the selected metrics, their order, and the frequency of packets were specified in the stream setup 
procedures.  In addition, at any time the sender could convey notification of carefully defined events, 
just like in push style.  In this diagram, the dashed line for the send_metrics() message is the sender's 
response to the prior request_metrics() solicitation message from the receiver.

The stopping and tear-down of streams in a pull framework is identical to its push-style counterpart.

An important point to understand about these 2 message sequence diagrams is that the sender is not 
necessarily a Leaf Node.  Aggregation and Filtering nodes also act as a sender of telemetry data.  
Likewise, the receiver is not necessarily a Reporting Node.  Aggregation and Filtering nodes also act 
as a receiver of telemetry data.  Instead, think of the diagrams as representing a single hop within a 
multi-hop end-to-end information flow.  In our architecture, a stream spans a single hop.

## Additional Flows

### Bootstrapping

This section describes the message flows among nodes that are necessary to establish and maintain
communication channels between Control nodes and all other types of nodes defined by this architecture.
In this section, the term "initiating node" refers to all node types other than a Control node.
The message flows in this section are illustrated in Figure ???.

Communication among nodes begins with Leaf, Aggregation, Filtering, and Reporting nodes initiating
network connections to a Control node.
Depending on data center policies and implementation, such connections may be more or less secure.
If security is being employed, the initiating node sends a *secure_connect* request to a Control node.
Otherwise, the initiating node sends a *non_secure_connect* request to a Control node.  In both cases,
the Control node responds to the request in order to create a communications channel for future messages.

The Control node next attempts to discover the capabilities of the initiating node by sending a
*query_capabilities* request to the initiating node.
The response to the *query_capabilities* request will include information on the presence or non-presence
of various features, plus the valid ranges of configurable options for those features.

The Control node next attempts to configure the initiating node by sending a *configure_node* request
to the initiating node.
It is presumed that the features and configurable values provided within the *configure_node* request
will be accepted by the initating node, because the available features and configurable values had
previously been known to the Control node via the *query_capabilities* response.
One scenario in which the initiating node might reject a *configure_node* request is if a specific
capability requires resources (e.g. memory) that have already been allocated to other tasks within
the initiating node.

Periodically, the intiating node can optionally send a *heartbeat* message to a Control node.
If the Control node considers the connection channel between itself and the initiating node to be
operational, then the Control node responds with a *heartbeat_ack* message to the sender of the
previously received *heartbeat* message.

<figure id=bootstrapping>
    <img src="./images/bootstrap.png">
    <figcaption><center>Figure 5: Bootstrapping</center></figcaption>
</figure>

### Negotiating Stream Parameters

This section describes the message flows among nodes that are necessary to establish a stream of
periodic metric reports, from a node that sends the metric reports (called the "sending node" or
"sender") to a node that receives the metric reports (called the "receiving node" or "receiver").
The message flows in this section are illustrated in Figure ???.

A Control node begins the establishment of a stream by sending a *setup_stream* request message to
the node that will receive the metric reports.
In most cases the request should succeed, because the Control node has previously discovered the
capabilities of the receiving node, as described in Section ???.

One scenario in which the receiving node might reject a *setup_stream* request is if a specific
capability requires resources (e.g. memory) that have already been allocated to previously
established streams at the receiving node.
A receiving node shall signal its rejection of a *setup_stream* request by sending a *reject* message
to the Control node.  The *reject* message should include a suggested set of stream parameters that
the receiving node is currently prepared to accept.

When a Control node's *setup_stream* request is rebuffed by the receiving node's *reject* message,
then the Control node can optionally attempt to send another *setup_stream* request to the receiving
node, but this new attempt could incorporate the stream parameters suggested by the receiving node
in the previous *reject* message response to the previous *setup_stream* request.

A receiving node shall signal its acceptance of a *setup_stream* request by sending an *accept* message
to the Control node.

A Control node continues establishment of a stream by sending a *setup_stream* request message to
the node that will send the metric reports.
In most cases the request should succeed, because the Control node has previously discovered the
capabilities of the sending node, as described in Section ???.

One scenario in which the sending node might reject a *setup_stream* request is if a specific
capability requires resources (e.g. memory) that have already been allocated to previously
established streams at the sending node.
A sending node shall signal its rejection of a *setup_stream* request by sending a *reject* message
to the Control node.  The *reject* message should include a suggested set of stream parameters that
the sending node is currently prepared to accept.

When a Control node's *setup_stream* request is rebuffed by the sending node's *reject* message,
then the Control node can optionally attempt to restart the entire negotiation by sending another *setup_stream* request to both the receiving and sending nodes, but this new attempt could incorporate the stream parameters suggested by the sending node
in the previous *reject* message response to the previous *setup_stream* request.

If stream parameters acceptable to both the receiving and sending nodes can not be provided within some number of retries, then the control node must send a *teardown_stream* message to the receiving node if that node accepted the previous *setup_stream* request from the control node.

<figure id=negotiating-stream-parms>
    <img src="./images/negotiating_stream_parms.png">
    <figcaption><center>Figure 6: Negotiating Stream Parameters</center></figcaption>
</figure>

### Changing Stream Parameters

This section specifies how a control node can change a stream's parameters.  If the stream is currently active, then the control node must first send a *stop_stream* message to both the sending and receiving nodes.

Next, the control node performs the procedures of the previous Section ???, including renegotiation if necessary.

Finally, the control node must send a *start_stream* message to both the sending and receiving nodes, in order to activate the stream.

<figure id=changing-stream-parms>
    <img src="./images/changing_stream_parms.png">
    <figcaption><center>Figure 7: Changing Stream Parameters</center></figcaption>
</figure>

### Aggregating Metrics

[WIP]

<figure id=aggregating-metrics>
    <img src="./images/aggregating_metrics.png">
    <figcaption><center>Figure 8: Aggregating Metrics</center></figcaption>
</figure>

### Filtering Metrics

[WIP]

<figure id=filtering-metrics>
    <img src="./images/filtering_metrics.png">
    <figcaption><center>Figure 9: Filtering Metrics</center></figcaption>
</figure>

### Storing Metrics

[WIP]

<figure id=storing-metrics>
    <img src="./images/storing_metrics.png">
    <figcaption><center>Figure 10: Storing Metrics</center></figcaption>
</figure>

---

# Data Pipelining

---

# Node Details

---

# Message Details

## Stream Management

The following messages are initiated by a control node towards a non-control node, for the purpose of managing telemetry streams.

### setup_stream

A *setup_stream* transaction is used either to establish a new telemetry stream, or change the parameters of an existing telemetry stream.

#### setup_stream_request

* *stream_ID* (handle_t): identifies either a new telemetry stream that is being setup, or an existing telemetry stream that is being changed.  This value shall be unique within the scope of streams known to both the requesting control node and the target non-control node.  It is further recommended that this value be unique across the entire data center domain being managed.
* *push* (boolean): if TRUE, the node at sender_address shall autonomously send periodic metric reports to the node at receiver_address, at a frequency to be calculated from interarrival_usec.  If FALSE, the node at sender_address shall send each metric report in response to a new request_metrics message from the node at receiver_address.
* *sender_address*: the network address (e.g. IP address) of the node that will send metric reports.
* *receiver_address*: the network address (e.g. IP address) of the node that will receive metric reports.
* *interarrival_usec* (uint_t): when parameter “push” is TRUE, this parameter specificies the time duration between successive metric reports autonomously sent by the sending node; otherwise, this parameter is ignored.
* *num_segments* (unsigned integer): the number of elements in the following array of segments.
* *segments*[]:
    * *reporting_format* (enum value_format_t): specifies the format in which a meter reports its value.  For example 64-bit unsigned integers, 32-bit signed integers, 16-bit floating point.
    * *num_meters* (unsigned integer): the number of elements in the following array of meters.
    * *meters*[]:
        * *name* (string): identifies a meter type.
        * *local_path* (string): identifies the local location of a meter.
        * *virtual_index* (uint_t): identifies a specific instance of a meter type at a local location.
        * *value_aggregation* (enum value_aggregation_t) specifies the aggregation type employed to report the interarrival period as a single value.  For example "current", "minimum", "maximum", "average".
        * *measurement_scale* (enum measurement_scale_t) specifies a label that implies which mathematical operations are valid for the purposes of statistical analysis.  For example "nominal", "ordinal", "interval", "ratio".
        * *emit_events* (boolean): if TRUE, notification of certain asynchronous events shall be autonomously send by the sending node to indicate infrequent conditions that may require attention (e.g. temperature too high, too many packet receive errors, CPU is mostly idle).  Note that such event reports may be sent without metric values specified for the stream.  Such event-only notifications do not factor into the frequency of metric reports specified by interarrival_usec.

#### setup_stream_accept

* *stream_ID* (handle_t): same semantics as the request message.

#### setup_stream_reject

* *stream_ID* (handle_t): same semantics as the request message.
* *result* (return_code_t): indicates the reason that the request was rejected.
* The remaining parameters are identical to those found in setup_stream_request.  In this case, they are considered suggestions by the target non-control node which would result in a successful stream setup.

### start_stream

A *start_stream* transaction is used to activate an existing telemetry stream.  A successful request results in the commencement of metric values being transferred from the sending node to the receiving node.

#### start_stream_request

* *stream_ID* (handle_t): identifies the telemetry stream that is being started, which was previously established via a setup_stream message exchange.

#### start_stream_response

* *stream_ID* (handle_t): same semantics as the request message.
* *result* (return_code_t): indicates either success or the reason that the request was rejected.

### stop_stream

A *stop_stream* transaction is used to deactivate an existing telemetry stream.  A successful request results in the cessation of metric values being transferred from the sending node to the receiving node.

#### stop_stream_request

* *stream_ID* (handle_t): identifies the telemetry stream that is being stopped, which was previously established via a setup_stream message exchange.

#### stop_stream_response

* *stream_ID* (handle_t): same semantics as the request message.
* *result* (return_code_t): indicates either success or the reason that the request was rejected.

### teardown_stream

A *teardown_stream* transaction is used to terminate an existing telemetry stream.  A successful request results removal of any shared state and freeing of any associated resources within the sending and receiving nodes of the stream.

#### teardown_stream_request

* *stream_ID* (handle_t): identifies the telemetry stream that is being torn down, which was previously established via a setup_stream message exchange.  Upon completion of this message exchange, the stream_ID is considered invalid.

#### teardown_stream_response

* *stream_ID* (handle_t): same semantics as the request message.
* *result* (return_code_t): indicates either success or the reason that the request was rejected.

## Telemetry Transport

The following messages are to used to communicate meter observations from a sending node to a receiving node.

### request_metrics

A *request_metrics* message is initiated by the receiving node to request that the sending node transmit meter observations towards the receiving node.  Note that this message in only used when the stream operates in *pull mode*.

* *stream_ID* (handle_t): identifies the relevant telemetry stream, which was previously established via a setup_stream message exchange.

### send_metrics

A *send_metrics* message is initiated by the sending node to transmit meter observations towards the receiving node.  If the stream operates in *pull mode*, then this message is a response to the receiving node's previous request_metrics request.

The inclusion, ordering, and formating of all meter values within this message shall be consistent with the inclusion, ordering, and formating of all meters specified as parameters of the most recent successfull setup_stream transaction for this stream.

* *stream_ID* (handle_t): identifies the relevant telemetry stream, which was previously established via a successful setup_stream message exchange.

* *timestamp* (timestamp_t): specifies the time that this message was created from the underlying sources.
* *num_segments* (unsigned integer): the number of elements in the following array of segments.
* *segments*[]:
    * *num_meters* (unsigned integer): the number of elements in the following array of meters.
    * *meters*[]:
        * *value*: a numerical characterization of a meter observation.

---

# Conformance

# Supporting Documents and Repositories

# License
## Open Web Foundation (OWF) CLA
**To Be Done** ideally we simply pull in another md file for license

Contributions to this Specification are made under the terms and conditions set forth in **Modified Open Web Foundation Agreement 0.9 (OWFa 0.9)**. (As of October 16, 2024)  (“Contribution License”) by:

**Instruction:** add in contributors

Usage of this Specification is governed by the terms and conditions set forth in **Modified OWFa 0.9 Final Specification Agreement (FSA)** (As of October 16, 2024) **(“Specification License”)**.

You can review the applicable Specification License(s) referenced above by the contributors to this Specification on the OCP website at <https://www.opencompute.org/contributions/templates-agreements>.

For actual executed copies of either agreement, please contact OCP directly.

NOTWITHSTANDING THE FOREGOING LICENSES, THIS SPECIFICATION IS PROVIDED BY OCP "AS IS" AND OCP EXPRESSLY DISCLAIMS ANY WARRANTIES (EXPRESS, IMPLIED, OR OTHERWISE), INCLUDING IMPLIED WARRANTIES OF MERCHANTABILITY, NON-INFRINGEMENT, FITNESS FOR A PARTICULAR PURPOSE, OR TITLE, RELATED TO THE SPECIFICATION. NOTICE IS HEREBY GIVEN, THAT OTHER RIGHTS NOT GRANTED AS SET FORTH ABOVE, INCLUDING WITHOUT LIMITATION, RIGHTS OF THIRD PARTIES WHO DID NOT EXECUTE THE ABOVE LICENSES, MAY BE IMPLICATED BY THE IMPLEMENTATION OF OR COMPLIANCE WITH THIS SPECIFICATION. OCP IS NOT RESPONSIBLE FOR IDENTIFYING RIGHTS FOR WHICH A LICENSE MAY BE REQUIRED IN ORDER TO IMPLEMENT THIS SPECIFICATION. THE ENTIRE RISK AS TO IMPLEMENTING OR OTHERWISE USING THE SPECIFICATION IS ASSUMED BY YOU. IN NO EVENT WILL OCP BE LIABLE TO YOU FOR ANY MONETARY DAMAGES WITH RESPECT TO ANY CLAIMS RELATED TO, OR ARISING OUT OF YOUR USE OF THIS SPECIFICATION, INCLUDING BUT NOT LIMITED TO ANY LIABILITY FOR LOST PROFITS OR ANY CONSEQUENTIAL, INCIDENTAL, INDIRECT, SPECIAL OR PUNITIVE DAMAGES OF ANY CHARACTER FROM ANY CAUSES OF ACTION OF ANY KIND WITH RESPECT TO THIS SPECIFICATION, WHETHER BASED ON BREACH OF CONTRACT, TORT (INCLUDING NEGLIGENCE), OR OTHERWISE, AND EVEN IF OCP HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

---  

\beginappendices  

# Glossary and Abbreviations
# References
# Another Appendix Section
