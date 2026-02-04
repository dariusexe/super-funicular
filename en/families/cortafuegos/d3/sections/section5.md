# 5. ENS medium security requirements {id=5}

28. The following are the fundamental security requirements that products must meet in order to be eligible for inclusion in the CPSTIC in this family under the ENS Medium categorisation.

29. Each requirement will be included within a security function, which will be composed of one or more fundamental security requirements.

30. The convention used in the descriptions of the RFS is as follows: 

    * {{ common_sections.requisitos_ens_medio.seleccion_multiple }}

    * {{ common_sections.requisitos_ens_medio.seleccion_unica }}

    * {{ common_sections.requisitos_ens_medio.asignacion }}

## 5.1 Administration {id=5.1}

31. They may be covered by the product or its operational environment.

32. **ADM.1** The TOE shall define the role [**assignment:** name of administrator role(s)] as an administrator role, and the role [**assignment:** name of non-administrator role(s)] as a non-administrator role for users of management interfaces. In addition, the TOE shall be capable of associating one or more roles with these users. 

33. **ADM.2M/FW** The TOE shall allow the following management functionalities to be performed [**multiple selection:** *locally*; *remotely*] through the management interfaces:

    * Configuration of session termination or lockout time upon detection of inactivity.

    * Creation, modification, and deletion of packet filtering rules.

    * [**assignment**: other manageable product functionalities].

34. **ADM.3** The TOE shall ensure that only users with administrator permissions are able to perform the functions described in **ADM.2M**.

## 5.2 Identification and authentication {id=5.2}

35. May be covered by the product or its operational environment.

36. **IAU.1M** The TOE shall identify and authenticate each administrator user and [**assignment:** *other product users*] before granting access to the management interfaces, except for the following functionalities [**assignment:** *list of functionalities*].

37. **IAU.2M** The TOE shall implement *[**multiple selection:** user lockout for [**assignment:** lockout time] after [**assignment:** number of attempts] failed attempts; permanent user lockout after [**assignment:** number of attempts] failed attempts; 2FA; [**assignment:** any other brute force attack prevention mechanism]]* to protect against brute force authentication attacks on management interfaces.

38. **IAU.3M** The TOE must have password management capabilities for users of management interfaces:

    1. The password length must be greater than or equal to 8 characters.

    2. The password must consist of at least one lowercase letter, one uppercase letter, one number, and one special character [‘!, @, #, $, %, ^, &, *, (, )’].

> <u>Application note:</u> This requirement could be modified if the TOE implements other authentication mechanisms.

39. **IAU.4** The TOE must [**multiple selection**: *lock; log out*] a user's session on the corresponding management interface after [**assignment:** *inactivity time less than or equal to 30 minutes*] of inactivity.

> <u>Application note:</u> The maximum downtime should be 30 minutes. If this time cannot be configured, a time longer than 30 minutes will only be permitted if it is a continuous monitoring interface that requires the user to have the session open in order to detect possible threats.

40. **IAU.5** When access is made using default credentials or the user has not been assigned credentials through the management interfaces, the TOE shall enforce [**multiple selection:** *change; establishment*] of credentials on the next access.

> <u>Application note:</u> This requirement shall be considered applicable only to those users who are created from the TOE once the TOE installation and secure configuration process has been completed.

## 5.3 Secure channels {id=5.3}

41. These may be covered by the product or its operational environment.

42. **COM.1** Protection of information in transit. The TOE shall establish secure channels when exchanging sensitive information with authorised entities: [**multiple selection:** *audit server;* [**assignment:** *other entities*]] or between different parts of the product, using [**multiple selection:** *IPSec; SSHv2 or higher; TLS 1.2 or higher; DTLS 1.2 or higher; HTTPS/TLS 1.2 or higher*] with the following cryptographic mechanisms [**assignment:** *list of mechanisms, cipher suites or elliptic curves authorised by the CCN for each protocol*].

> <u>Application note:</u> If you select the audit server option, you must map COM with A.PSS in the table in section [3.3](#3.3).

43. **COM.2** The TOE shall allow the communication channels defined in **COM.1** to be initiated by itself or by authorised entities.

44. **COM.3** The TOE shall use digital certificates for authentication when using any of the protocols defined in **COM.1**.

45. **COM.4** Protection of administration channel information. The TOE shall establish secure channels when exchanging information with remote users, using [**multiple selection:** *IPsec; SSHv2 or higher; TLS 1.2 or higher; DTLS 1.2 or higher; HTTPS/TLS 1.2 or higher*] with the following cryptographic mechanisms [**assignment:** *list of mechanisms or suites authorised by the CCN for each protocol*].

## 5.4 Cryptography {id=5.4}

46. These may be covered by the product or its operating environment.

47. **CIF.1** The TOE shall only allow the use of cryptographic mechanisms: [**assignment:** *list of mechanisms*] authorised by the CCN. The strength of the key used shall be that indicated in the ENS MEDIA Category guide, in accordance with the established threat level.

## 5.5 Installation and updating {id=5.5}

48. **ACT.1** The TOE shall offer the possibility to check the current version of the firmware/software and shall be able to [**single selection:** *update automatically; initiate updates manually*] and [**selection:** *check for new updates available; no other*].

49. **ACT.2M** The TOE shall use [**single selection:** *published hashes; digital signature mechanisms*] authorised by the CCN to authenticate firmware/software updates before installing them.

50. **ACT.3** Firmware/software updates shall only be permitted to users with an administrator role in the corresponding management interface.

51. **ACT.4** If the TOE is a software application, it must be packaged in such a way that, if removed, it leaves no trace of its installation (except for configurations and output or audit files).

52. **ACT.5** If the TOE is a software application, it shall not download or modify its own binary code.

> <u>Application note:</u> This requirement does not apply if the TOE is updated automatically, as permitted in ACT.1.

## 5.6 Auditing {id=5.6}

53. These may be covered by the product or its operating environment.

54. **AUD.1M/FW** The product must generate audit logs when any of the following events occur:

    1. At the start and end of auditing functions.

    2. Login and logout of registered users.

    3. Changes to user credentials.

    4. Changes to product configuration as defined in **ADM.2M**.

    5. Events related to product functionality:

        * Application of filtering rules whose assigned operation is to save to the activity log.

        * [**assignment:** *list of events*].

55. **AUD.2** Audit logs shall contain at least the following information: date and time of the event, type of event identified, result of the event, user who produced the event.

> <u>Application note:</u> If the outcome of an event has more than one possible value (typically, successful or failed), **AUD.1** must consider generating an audit for all possible outcomes of the event.

56. **AUD.3** The following access policy shall apply to audit logs:

    1. Read: authorised users.

    2. Modification: no users.

    3. Deletion: [**single selection**: *administrators only; no users*]

57. **AUD.4** The TOE shall be capable of storing the generated audit information within itself and [**single selection**: transmitting the generated audit information to an external entity using a secure channel COM.1; not transmitting the generated audit information].

58. **AUD.5** The TOE shall [**single selection:** overwrite records according to the oldest first criterion; send to an external entity and delete; other option validated by the CPSTIC] in the event that the storage space for records reaches its limit.

## 5.7 Protection of credentials and sensitive data {id=5.7}

59. **PSC.1** In the event that the TOE stores [**multiple selection:** *credentials; private keys; [**assignment**: other critical security parameters*], these shall not be stored in clear text, but rather cryptographic protection mechanisms that comply with **CIF.1** shall be used.

## 5.8 Protection of the product and its services {id=5.8}

60. **PRO.1** The TOE shall be capable of performing a test during product start-up or power-up, [**multiple selection:** *periodically during normal product operation; upon request by an authorised user; none*] to verify the integrity of the software/firmware, [**multiple selection:** *the correct functioning of cryptographic mechanisms; [**assignment**: other]; none*].

## 5.9 Anti-exploitation capabilities {id=5.9}

61. **EXP.1** In the case of a software application TOE, it shall not request the allocation of any explicit system memory address, nor shall it allocate memory with simultaneous write and execute permissions when running.

62. **EXP.2** If the TOE is a software application, it shall be configured by default with file permissions that protect it from unauthorised access.

> <u>Application note:</u> In the event that the TOE is distributed as a virtual machine composed of core software installed on a conventional operating system, these requirements shall also be considered applicable and shall apply solely to said core software.

## 5.10 Firewall {id=5.10}

63. **FWL.1** The TOE shall perform stateful traffic filtering on the network packets it processes.

64. FWL.2 The TOE shall have the capability to process and inspect packets of the following network protocols: ICMPv4[^3], ICMPv6[^4], IPv4[^5], IPv6[^6], TCP[^7], UDP[^8] in order to allow:

    1. Defining packet filtering rules based on source and destination addresses, source and destination ports, type and code, or interface.

    2. Using the following basic filtering operations: allow, deny, and log.

    3. Assigning rules to the product's network interfaces in the order established by the administrator.

65. **FWL.3** The default behaviour of the TOE shall be to deny all packets that do not match any rule.

66. **FWL.4** The TOE shall consider a session to be terminated based on the following: [**multiple selection:** session inactivity time, expected information flow termination]

[^3]: Internet Control Message Protocol version 4
[^4]: Internet Control Message Protocol version 6
[^5]: Internet Protocol version 4
[^6]: Internet Protocol version 6
[^7]: Transmission Control Protocol
[^8]: User Datagram Protocol