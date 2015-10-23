# Table of Contents
* [Integration Overview](#integration-overview)
  * [Description](#description)
  * [Customer Experience](#customer-experience)
    * [Web Chat](#web-chat)
    * [All Other Media Types](#all-other-media-types)
  * [Agent Experience](#agent-experience)
    * [Interaction With a Glance Session Key](#interaction-with-a-glance-session-key)
    * [Interaction Without a Glance Session Key](#interaction-without-a-glance-session-key)
* [Customer Requirements](#customer-requirements)
* [Agent Requirements](#agent-requirements)

# Integration Overview

## Description

The Glance integration allows a customer to easily initiate a Glance cobrowse session from a web chat with a single click. The agent can also join the Glance cobrowse session with a single click. For interactions without an associated Glance Session Key, the agent's integration allows them to easily join a Glance cobrowse session once the Session Key is known.

## Customer Experience

### Web Chat

For customers connecting to the contact center via web chat, they will be presented with a list of links to be able to start a screen share with an agent. The customer can hover over any of the links to get an extended description of the contents of the page. When a customer initiates a session, their link will be opened in a new tab in their browser and a message will be inserted into the chat to let the agent know that a Glance cobrowse session has been started.

  [[img/customer1.png]]

### All Other Media Types

For non-chat media types, the customer will not have an interface to start sessions. If they would like to participate in a session with the agent, the customer will browse the company's website and intiate a Glance cobrowse session via the embedded Glance cobrowse widget (OOTB Glance functionality). The customer will then communicate the Session Key to the agent so they can join.

## Agent Experience

### Interaction With a Glance Session Key

If the selected interaction has the attribute _webtools_glanceSessionKey_ set, when clicked, the Glance cobrowse client button will launch the agent's default browser with a URL to auto-join the session. 

  [[img/addin1.png]]

### Interaction Without a Glance Session Key

If the selected interaction does not have a value for _webtools_glanceSessionKey_ or no interaction is selected, when clicked, the Glance cobrowse client button will prompt the agent for a Glance Session Key. When the agent enters the key and clicks the _Join Session_ button, it will launch the agent's default browser with a URL to auto-join the session. 

  [[img/addin2.png]]
  
# Customer Requirements

The customer side is all JavaScript-based and does not require any downloads. Any modern browser with full JavaScript support will work.

# Agent Requirements

* Interaction Client .NET Edition or Interaction Desktop
* CIC 4.0 (any SU/Release)
* .NET 4.5
* Modern web browser with full JavaScript support