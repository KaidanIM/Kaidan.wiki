## XMPP Extension Protocols (XEPs)

| XEP                       | Version | Comment|
| --------------------------| ------- | ------ |
| [XEP-0030](https://xmpp.org/extensions/xep-0030.html): Service Discovery            | v2.2 | |
| [XEP-0054](https://xmpp.org/extensions/xep-0054.html): vcard-temp                   | v1.2 | Only used for avatars |
| [XEP-0091](https://xmpp.org/extensions/xep-0091.html): Legacy Delayed Delivery      | v1.4 | Read-only |
| [XEP-0153](https://xmpp.org/extensions/xep-0153.html): vCard-Based Avatars          | v1.0 | |
| [XEP-0184](https://xmpp.org/extensions/xep-0184.html): Message Delivery Receipts    | v1.2 | |
| [XEP-0199](https://xmpp.org/extensions/xep-0199.html): Ping                         | v2.0 | |
| [XEP-0203](https://xmpp.org/extensions/xep-0203.html): Delayed Delivery             | v0.1 | |
| [XEP-0280](https://xmpp.org/extensions/xep-0280.html): Message Carbons              | v0.8 | |
| [XEP-0352](https://xmpp.org/extensions/xep-0352.html): Client State Indication      | v0.2 | |

### XMPP Core RFCs
Kaidan supports these RFCs:
* RFC-6120: Extensible Messaging and Presence Protocol (XMPP): Core
* RFC-6121: Extensible Messaging and Presence Protocol (XMPP): Instant Messaging and Presence

### Planned XEPs

For file sharing we want to use Stateless Inline Media Sharing (SIMS) of [XEP-0385](https://xmpp.org/extensions/xep-0385.html), that is able to handle a combination of Bit of Binary for a thumbnail, HTTP file upload for asynchronous file sharing and Jingle for direct client-to-client sharing.

For end-to-end encryption we want to use the new OpenPGP specifications in [XEP-0373](https://xmpp.org/extensions/xep-0373.html) and [XEP-0374](https://xmpp.org/extensions/xep-0374.html). For users who want that their messages can't be decrypted later in any way by anyone and who don't care about not having message archiving and synced clients, we want to also provide OMEMO.