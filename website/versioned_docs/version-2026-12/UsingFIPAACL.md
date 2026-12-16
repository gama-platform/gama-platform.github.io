---
title: "Using FIPA ACL"
---


The `fipa` skill lets agents exchange messages using communication acts (performative labels such as `inform`, `request` or `propose`). A conversation can follow a supported interaction protocol, which constrains the acts and their order, or use `no-protocol`, where the model defines the exchange.

For the protocol definitions, see the [FIPA interaction protocols](https://www.fipa.org/repository/ips.php3) and the specifications for [Contract Net](https://www.fipa.org/specs/fipa00029/index.html) and [Request](https://www.fipa.org/specs/fipa00026/index.html). GAMA's built-in protocols and performatives are listed in the [`fipa` skill reference](BuiltInSkills#fipa).

## Enable communication

Attach `fipa` to every species whose agents need to send or receive FIPA messages:

```gaml
species negotiator skills: [fipa] {
  // Add reflexes that start conversations or process messages.
}
```

Agents in a conversation must have the `fipa` skill. A species can combine it with other skills.

## Start a conversation

Use `start_conversation` to choose the recipients, protocol, first performative and message contents. This example follows GAMA's `fipa-propose` protocol: the initiator proposes, and a participant can accept or reject the proposal.

```gaml
global {
  Participant participant;

  init {
    create Initiator;
    create Participant returns: participants;
    participant <- participants at 0;
  }
}

species Initiator skills: [fipa] {
  reflex send_proposal when: time = 1 {
    do start_conversation(
      to: [participant],
      protocol: 'fipa-propose',
      performative: 'propose',
      contents: ['Would you like to take part?']
    );
  }

  reflex read_acceptances when: !empty(accept_proposals) {
    loop reply over: accept_proposals {
      write 'Accepted: ' + string(reply.contents);
    }
  }
}

species Participant skills: [fipa] {
  reflex accept_proposal when: !empty(proposes) {
    message proposal <- proposes at 0;
    do accept_proposal(message: proposal, contents: ['Yes']);
  }
}
```

Use one of the supported protocol names: `fipa-brokering`, `fipa-contract-net`, `fipa-iterated-contract-net`, `fipa-propose`, `fipa-query`, `fipa-request`, `fipa-request-when`, or `fipa-subscribe`. The name `no-protocol` selects an unconstrained conversation. Protocols constrain which agent can send each performative and which acts can follow. The bundled **Recipes / Using the FIPA Skill** examples show common exchanges.

## Read and reply to messages

The `fipa` skill provides `mailbox`, which contains unread messages, and performative-specific lists such as `proposes`, `requests` and `informs`. Check the relevant list before processing messages. Reading a message's `contents` marks it as read; read messages are then excluded from the unread mailbox and performative lists.

Reply to a received message with an action matching the performative, such as `accept_proposal(message: proposal, contents: ['Yes'])`. The recipient is taken from the message. Use the generic `reply` action for a user-defined performative in a `no-protocol` conversation; standard FIPA performatives have their own actions.

## End a conversation

With a supported protocol, the conversation reaches its end when the participants complete the protocol's terminal steps. In a `no-protocol` conversation, send `end_conversation` in response to a received message when the exchange is complete. The skill removes an ended conversation from `conversations` after its messages have been read.

## Message and conversation data

Messages have fields including `contents`, `sender`, `receivers`, `unread`, `emission_timestamp` and `recention_timestamp` (the field's spelling in GAML). See the [`message` data type](DataTypes#message) for the full description.

The `conversations` list contains conversation objects. Their fields include `messages`, `protocol`, `initiator`, `participants` and `ended`. See the [`conversation` data type](DataTypes#conversation) for details.
