# 6. High ens security requirements {id=6}

67. The following are the fundamental security requirements that products must meet in order to be eligible for inclusion in the CPSTIC in this family under the High ENS categorisation.

68. The convention used in the RFS descriptions is as follows:

    * <u>Multiple selection:</u> at least one option from those indicated in the RFS must be selected and included in the security statement. Example:

        RFS: Product administration [**multiple selection:** *local; remote*]

        DS: Local and remote product administration

    * <u>Single selection:</u> Only one option from those indicated in the RFS must be selected and included in the security statement. Example:

        RFS: Product administration [**single selection:** *local; remote*]

        DS: Local product management

    * <u>Assignment:</u> The list of options that apply to the TOE must be specified (there may be none). Example:

        RFS: The TOE shall identify and authenticate each administrator user and [**assignment:** other product users] before granting access.

## 6.1 ENS Medium {id=6.1}

69. The product must comply with all the essential safety requirements described in section [5](#5), except those with the nomenclature *SF.XM*. In these cases, the requirements to be met shall be those included in this section with the nomenclature *SF.XA*.

## 6.2 Administration {id=6.2}

70. **ADM.2A/FW** The TOE must allow the following management functions to be performed [**selection:** *locally; remotely*] through the management interfaces:

    * Configuration of session termination or lockout time upon detection of inactivity.

    * Creation, modification, and deletion of packet filtering rules.

    * Start and stop services related to firewall functionality.

    * Enable and disable [selection: automatic checks for available updates; automatic updates].

    > <u>Application note:</u> This management feature will be considered applicable if the ‘update automatically’ option is selected in requirement ACT.1.

    * Cryptographic key management.

    * [**assignment:** other manageable product features].

## 6.3 Identification and authentication {id=6.3}

71. These may be covered by the product or its operating environment.

72. **IAU.1A** The TOE shall identify and authenticate each user before granting access to the management interfaces.

73. **IAU.2A** The TOE shall implement two-factor authentication (2FA) for user logins to the management interfaces.

74. **IAU.3A** The TOE shall have the ability to manage passwords for users of management interfaces:

    1. The password length shall be greater than or equal to 12 characters.

    2. The password must consist of at least one lowercase letter, one uppercase letter, one number, and one special character [‘!, @, #, $, %, ^, &, *, (, )’].

    > <u>Application note:</u> This requirement could be modified if the TOE implements other authentication mechanisms.

75. **IUA.6** The TOE shall allow users to log out of their own session.

## 6.4 Cryptography {id=6.4}

76. These may be covered by the product or its operational environment.

77. **CIF.1** The TOE shall only allow the use of cryptographic mechanisms: [**assignment:** *list of mechanisms*] authorised by the CCN. The strength of the key used shall be as indicated in that guide for ENS Category HIGH, and in accordance with the established threat level.

## 6.5 Installation and updating {id=6.5}

78. **ACT.2A** The TOE shall use digital signature mechanisms authorised by the CCN to authenticate firmware/software updates before installing them.

## 6.6 Auditing {id=6.6}

79. **AUD.1A/FW** The product must generate audit logs when any of the following events occur:

    1. At the start and end of audit functions.

    2. Login and logout of registered users.

    3. Changes to user credentials.

    4. Changes to product configuration as defined in ADM.2A.

5. Events related to product functionality:

    * Application of filtering rules whose assigned operation is to save to the activity log.

    * [**assignment:** *list of events*].

## 6.7 Time stamps {id=6.7}

80. **STM.1** The TOE shall be capable of stamping audit logs with a reliable time source.

81. **STM.2** The TOE shall [**selection**: *allow administrator users to set the date and time manually; obtain timestamps from the platform on which it is installed; synchronise with an NTP server*].

# 6.8 Communications {id=6.8}

82. **COM.DTLSC.1** The TOE shall verify that the identifier presented by the server complies with [**multiple selection:** *Common Name (CN); Subject Alternative Name (SAN)*].

83. **COM.DTLSC.2** The TOE shall not establish the communication channel if the server certificate is invalid [**single selection:** *without any administrator override mechanism; except with the following administrator override: if the TOE is unable to determine the revocation status, the TOE shall allow the administrator to provide an override authorisation to establish the connection for each certificate.*].

84. **COM.DTLSC.3** The TOE shall prohibit the use of the following extensions:

    1. Early data extension.

    2. Post-handshake client authentication.

85. **COM.DTLSC.4** The TOE must [**single selection:** *not use PSKs; use only PSK in DTLS 1.3 session resumption with forward secrecy*].

86. **COM.DTLSC.5** The TOE shall [**single selection:** *support secure renegotiation in DTLS 1.2 through the use of the ‘renegotiation_info’ extension; reject renegotiation attempts in [**multiple selection**: DTLS 1.2; DTLS 1.3]*].

87. **COM.DTLSC.6** The TOE must [**single selection:** *terminate the DTLS session; silently discard the record*] if the MAC received from the server in the handshake is invalid.

88. **COM.DTLSC.7** The TOE must detect and silently discard repeated messages for:

    1. Previously received DTLS registrations.

    2. DTLS registrations that are too old to fit in the sliding window.

    > <u>Application note:</u> Requirements **COM.DTLSC.1**, **COM.DTLSC.2**, **COM.DTLSC.3**, **COM.DTLSC.4**, **COM.DTLSC.5**, **COM.DTLSC.6** and **COM. DTLSC.7** requirements shall be considered applicable if a DTLS channel is declared (regardless of whether the channel requires mutual authentication or not) in **COM.1** or **COM.4** in which the TOE acts as a client, applying them separately to each DTLS channel declared in both requirements.

89. **COM.DTLSC.8** The TOE must support DTLS communications with mutual client authentication using X.509v3 certificates.

90. **COM.DTLSS.1** The TOE must deny connections from clients using DTLS versions lower than 1.2.

91. **COM.DTLSS.2** The TOE must not continue handshake attempts in which it cannot correctly validate the cookie returned by the client in the ClientHello message.

92. **COM.DTLSS.3** The TOE must authenticate itself using X.509v3 certificates.

> <u>Application note:</u> The **COM.DTLSC.8** requirement shall be considered applicable in the event that a DTLS channel with mutual authentication is declared in **COM.1** or **COM.4** in which the TOE acts as a client, applying them separately to each DTLS channel declared in both requirements.

93. **COM.DTLSS.4** The TOE must [**single selection:** *terminate the DTLS session; silently discard the record*] if the MAC received from the client in the handshake is invalid.

94. **COM.DTLSS.5** The TOE must detect and silently discard repeated messages for:

    1. Previously received DTLS registrations.

    2. DTLS registrations that are too old to fit in the sliding window.

95. **COM.DTLSS.6** The TOE must [**single selection:** *not support session resumption or session tickets; support session resumption based on session IDs according to RFC 5246 (TLS1.2); support session resumption based on session tickets according to RFC 5077*].

96. **COM.DTLSS.7** The TOE must prohibit the use of the *early data* extension.

97. **COM.DTLSS.8** The TOE must [**single choice:** *not use PSKs; only use PSK in DTLS 1.3 session resumption with forward secrecy*].

98. **COM.DTLSS.9** The TOE must [**single selection:** *support secure renegotiation in DTLS 1.2 through the use of the “renegotiation_info” extension; reject renegotiation attempts in [**multiple selection:** DTLS 1.2; DTLS 1.3]*].

> <u>Application note:</u> The requirements **COM.DTLSS.1**, **COM.DTLSS.2**, **COM.DTLSS.3**, **COM.DTLSS.4**, **COM.DTLSS.5**, **COM.DTLSS.6**, **COM.DTLSS.7**, **COM. DTLSS.8**, and **COM.DTLSS.9** requirements shall be considered applicable if a DTLS channel is declared (regardless of whether the channel requires mutual authentication or not) in **COM.1** or **COM.4** where the TOE acts as a server, applying them separately to each DTLS channel declared in both requirements.

99. **COM.DTLSS.10** The TOE shall support DTLS communications with mutual client authentication using X.509v3 certificates and shall reject the connection if the client does not provide a client certificate or if the client certificate cannot be successfully validated by the TOE (except in the case of override mechanisms that may be defined in **COM.DTLSS.10**).

100. **COM.DTLSS.11** The TOE must not establish the communication channel by default if the client certificate is invalid. In addition, the TOE [**single selection:** *shall not implement any administrator override mechanism; shall require administrator authorization to establish the connection if the TOE fails to determine the revocation status] of the certificate presented by the client*].

101. **COM.DTLSS.12** The TOE must not establish a DTLS channel if the *distinguished name (DN)* or *Subject Alternative Name (SAN)* contained in the client certificate does not match the expected identifier.

> <u>Application note:</u> The requirements **COM. DTLSS.10, COM.DTLSS.11, and COM.DTLSS.12 shall be considered applicable in the event that a DTLS channel with mutual authentication is declared in COM.1 or COM.4 in which the TOE acts as a server, applying them separately to each DTLS channel declared in both requirements.

102. **COM.TLSC.1** The TOE must verify that the identifier presented by the server complies with [**multiple selection: multiple selection:** *Common Name (CN); Subject Alternative Name (SAN)*].

103. **COM.TLSC.2** The TOE must not establish the communication channel if the server certificate is invalid [**single selection:** *must not implement any administrator override mechanism; must require administrator authorization to establish the connection if the TOE fails to determine the revocation status*] of the certificate presented by the client].

104. **COM.TLSC.3** The TOE must prohibit the use of the following extensions:

    1. *Early data extension.*

    2. *Post-handshake client authentication.*

105. **COM.TLSC.4** The TOE must [**single selection:** *not use PSKs; use only PSK in TLS 1.3 session resumption with forward secrecy*].

106. **COM.TLSC.5** The TOE must [**single selection:** *support secure renegotiation in TLS 1.2 through the use of the “renegotiation_info” extension; reject renegotiation attempts in [**multiple selection:** TLS 1.2; TLS 1.3]*].

> <u>Application note:</u> Requirements **COM.TLSC.1**, **COM.TLSC.2**, **COM.TLSC.3**, **COM. TLSC.4**, and **COM.TLSC.5** requirements shall be considered applicable if a TLS channel is declared (regardless of whether the channel requires mutual authentication or not) in **COM.1** or **COM.4** where the TOE acts as a client, applying them by

107. **COM.TLSC.6** The TOE must support TLS communications with mutual client authentication using X.509v3 certificates.

> <u>Application note:</u> Requirement **COM.TLSC.6** shall be considered applicable in the event that a TLS channel with mutual authentication is declared in **COM.1** or **COM.4** in which the TOE acts as a client, applying them separately to each TLS channel declared in both requirements.

108. **COM.TLSS.1** The TOE must deny connections from clients using DTLS versions lower than 1.2.

109. **COM.TLSS.2** The TOE must authenticate itself using X.509v3 certificates.

110. **COM.TLSS.3** The TOE must [**single selection:** *not resume sessions; support session resumption based on session IDs according to RFC 5246 (TLS1.2); support session resumption based on session tickets according to RFC 5077 (TLS 1.2), support session resumption according to RFC 8446 (TLS 1.3)*].

111. **COM.TLSS.4** The TOE must prohibit the use of the *early data* extension.

112. **COM.TLSS.5** The TOE must [**single selection:** *not use PSKs; only use PSK in TLS 1.3 session resumption with forward secrecy*].

113. **COM.TLSS.6** The TOE must [**single selection:** *support secure renegotiation in TLS 1.2 through the use of the “renegotiation_info” extension; reject renegotiation attempts in [**multiple selection**: TLS 1.2; TLS 1.3]*].

> <u>Application note:</u> Requirements **COM.TLSS.1**, **COM.TLSS.2**, **COM.TLSS.3**, **COM.TLSS.4**, **COM.TLSS.5**, and **COM. TLSS.6** requirements shall be considered applicable if a TLS channel is declared (regardless of whether the channel requires mutual authentication or not) in **COM.1** or **COM.4** where the TOE acts as a server, applying them separately to each TLS channel declared in both

114. **COM.TLSS.8** The TOE must support TLS communications with mutual client authentication using X.509v3 certificates and reject the connection if the client does not provide a client certificate or if the client certificate cannot be successfully validated by the TOE (except in the case of override mechanisms that may be defined in **COM.TLSS.9**).

115. **COM.TLSS.9** The TOE shall not establish the communication channel by default if the client certificate is invalid. In addition, the TOE [**single selection:** *shall not implement any administrator override mechanism; shall require administrator authorization to establish the connection if the TOE fails to determine the revocation status] of the certificate presented by the client*].

116. **COM.TLSS.10** The TOE must not establish a TLS channel if the identifier contained in the client certificate does not match the expected identifier for that client. If the identifier is a *Fully Qualified Domain Name (FQDN)*, the TOE must compare the identifiers according to RFC 6125. Otherwise, the TOE will analyze the certificate identifier and compare it to the expected client identifier.

> <u>Application note:</u> Requirements **COM.TLSS.8**, **COM.TLSS.9**, and **COM.TLSS.10** shall be considered applicable in the event that a TLS channel with mutual authentication is declared in **COM.1** or **COM.4** in which the TOE acts as a server, applying them separately to each TLS channel declared in both requirements.

117. **COM.IPSEC.1** The TOE shall implement the IPSEC architecture as specified in RFC 8821, in tunnel mode.

118. **COM.IPSEC.2** The TOE shall ensure that the IKE protocol implements end-to-end authentication using electronic signatures, with X.509v3 certificates.

119. **COM.IPSEC.3** The TOE shall ensure that the lifetimes of the security associations (SA) of the IKE protocols can be configured by an administrator based on the number of packets, traffic volume, and/or elapsed time.

120. **COM.IPSEC.4** The TOE shall generate the secret value X used in the Diffie-Hellman key exchange (“x” in gx mod p) with a bit length of at least twice the “security bits” associated with the negotiated DH group.

121. **COM.IPSEC.6** The TOE shall implement the IPSEC ESP protocol as defined in RFC 4303 using integrity, authenticity, and confidentiality protection mechanisms authorized by the CCN.

122. **COM.IPSEC.7** The TOE shall generate nonces for exchange in IKE. The probability of repeating a nonce during the lifetime of a given IPSec SA shall be less than or equal to 1/(2128).

123. **COM.IPSEC.8** The TOE shall validate that the server certificate contains, in the Subject Distinguished Name or Subject Alternative Name fields, the identifier of the server configured for the connection. Otherwise, it shall terminate the connection.

> <u>Application note:</u> The **COM.IPSEC.X** requirements shall be considered applicable if an IPSec channel is declared in **COM.1** or **COM.4**, applying them separately to each IPSec channel declared in both requirements.

124. **COM.NTP.1** The TOE shall support only the following versions of NTP: [**multiple selection:** *NTP v3; NTP v4*].

125. **COM.NTP.2** The TOE shall update the system time using [**multiple selection**:

    1. *A communication channel [multiple selection: IPSec; DTLS] with the NTP server;*

2. *Authentication using [multiple selection: HMAC-SHA-256; HMAC-SHA-384; HMAC-SHA-512; AES-CMAC-128; AES-CMAC-256]].*

126. **COM.NTP.3** The TOE shall not update the system time if it is received from broadcast and/or multicast addresses.

127. **COM.NTP.4** The TOE shall support the configuration of at least 3 NTP time sources in the operational environment.

> <u>Application note:</u> The **COM.NTP.X** requirements will be considered applicable if the “synchronize with an NTP server” option is selected in requirement **STM.2**.

128. **COM.SSH.1** The TOE shall implement SSH v2 acting as [**multiple selection:** *client; server*] in accordance with RFCs 4251, 4252, 4253, and 4254.

129. **COM.SSH.2** If the TOE acts as an SSH server, the TOE must support the following authentication methods in user sessions: [**multiple selection**: *password; interactive keyboard; public key with [**selection:** ecdsa-sha2-nistp256; ecdsa-sha2-nistp384; ecdsa-sha2-nistp521; x509v3-ecdsa-sha2-nistp256; x509v3-ecdsa-sha2-nistp384; x509v3-ecdsa-sha2-nistp521]*].

130. **COM.SSH.3** The TOE shall discard packets larger than [**assignment**: number of bytes between 35000 and 1 GB] in an SSH transport connection.

131. **COM.SSH.4** The TOE shall use SSH KDF as defined in [**multiple selection:** *RFC 4253 (Section 7.2); RFC 5656 (Section 4)*].

> <u>Application note:</u> The RFC chosen in the selection will depend on the key exchange scheme defined in COM.1 or COM.4 for each SSH communication channel defined in those requirements.

132. **COM.SSH.5** The TOE must ensure that [**selection:** *a session key is regenerated; the connection is terminated*] if any of the following thresholds are reached:

    1. One hour of connection.

    2. No more than 1 GB of data transmitted.

    3. No more than 1 GB of data received.

> <u>Application note:</u> The **COM.SSH.X** requirements will be considered applicable if an SSH channel is declared in **COM.1** or **COM.4**, applying them separately to each SSH channel declared in both requirements.

## 6.9 Certificates {id=6.9}

133. **CERT.1** The TOE must validate certificates according to the following rules:

1. Certificate validation according to RFC 5280 and certification path validation supporting a minimum of 3 certificates per path.

    2. The certification path must end with a certificate from a trusted CA designated as a trusted anchor.

3. The TOE must validate the certification path by ensuring that the certificates of all CAs that make up the certification path contain the *basicConstraints* extension with the *CA* flag set to *TRUE*.

    4. The TOE must validate the revocation status of the certificate using [**selection:** *the Online Certificate Status Protocol (OCSP) as specified in RFC 6960; a Certificate Revocation List (CRL) as specified in section 6.3 of RFC 5280; a Certificate Revocation List (CRL) as specified in section 5 of RFC 5759*].

    5. The TOE must validate the *extendedKeyUsage* field according to the following rules:

        * Certificates used for trusted updates and executable code integrity checks have the value *Code Signing purpose (id-kp 3 with OID 1.3.6.1.5.5.7.3.3) in the extendedKeyUsage* field.

                * Certificates presented by a server in TLS communications must have the value *Server Authentication purpose (id-kp 1 with OID 1.3.6.1.5.5.7.3.1)* in the *extendedKeyUsage* field.

        * Certificates presented by a client in TLS communications must have the value *Client Authentication purpose (id-kp 2 with OID 1.3.6.1.5.5.7.3.2)* in the *extendedKeyUsage* field.

        * OCSP certificates presented for OCSP responses must have the OCSP *Signing purpose (id-kp 9 with OID 1.3.6.1.5.5.7.3.9)* value in the *extendedKeyUsage* field.

134. **CERT.2** The TOE must consider a certificate to be a CA certificate only if the *basicConstraints* extension is present in the certificate and the CA flag is set to *TRUE*.

135. **CERT.3** The TOE shall use X.509v3 certificates as defined in RFC 5280 to support authentication in the protocols [**selection:** *DTLS; HTTPS; IPSec; SSH; TLS; no protocol*] and [**selection:** *code signatures for software updates; [**assignment:** other uses]; no additional uses*].

136. **CERT.4** In the event that the TOE cannot establish a connection to determine the validity of a certificate, the TOE shall [**selection:** *allow the administrator to decide whether to accept the certificate; accept the certificate; not accept the certificate*].

> <u>Application note:</u> Requirements **CERT.1**, **CERT.2**, **CERT.3**, and **CERT.4** shall be considered applicable in the event that the TOE validates certificates in communications (TLS, DTLS, or IPSec) or in updates.

137. **CERT.5** The TOE must generate a *Certificate Request* as specified in RFC 2986 and be able to provide the following information in the request: public key and [**selection:** *device-specific information; Common Name; Organization; Organization Unit; Country*].

138. **CERT.6** The TOE must validate the certificate chain from the *Root CA* until it receives the *CA Certificate Response*.

> <u>Application note:</u> Requirements **CERT.5** and **CERT.6** shall be considered applicable if the TOE allows the generation of X509 certificates.

## 6.10 Firewall {id=6.10}

139. **FWL.5** The TOE must ensure that the in-memory contents of any network packet transmitted by the TOE are made unavailable after transmission.

140. **FWL.6** The TOE shall:

    1. Accept a network packet without processing stateful traffic filtering rules if it matches an established session allowed for the following protocols: TCP, UDP, [**selection:** *ICMP; no other protocols*] based on the following attributes of the network packet:

        * TCP: source and destination addresses, source and destination ports, sequence number, Flags;

        * UDP: source and destination addresses, source and destination ports;

        * [**selection:** *‘ICMP: source and destination addresses, type, [**selection:** code, [**assignment:** list of matching attributes]]’; no other protocol]*.

    2. Remove existing traffic flows from the set of established traffic flows based on the following: [**selection:** *session idle time; expected information flow completion*].

141. **FWL.7** The TOE shall apply the following default stateful traffic filtering rules to all network traffic:

    1. The TOE shall discard and be capable of [**selection**: *counting; logging*] packets that are invalid fragments;

    2. The TOE shall discard and be capable of [**selection**: *counting; logging*] fragmented packets that cannot be fully reassembled.

    3. The TOE shall discard and be capable of logging packets whose source address is defined as belonging to a broadcast network.

    4. The TOE shall discard and be capable of recording packets whose source address is defined as belonging to a multicast network.

    5. The TOE shall discard and be capable of recording network packets whose source address is defined as a loopback address.

    6. The TOE shall discard and be able to log network packets whose source or destination address is defined as unspecified (i.e., 0.0.0.0) or as an address “reserved for future use” (i.e., 240.0.0.0/4), as specified in RFC 5735 for IPv4.

    7. The TOE shall discard and be able to log network packets whose source or destination address is defined as an “unspecified address” or an address “reserved for future definition and use” (i.e., unicast addresses not in this address range: 2000::/3), as specified in RFC 3513 for IPv6.

    8. The TOE shall discard and be capable of logging network packets with the IP options: Loose Source Routing, Strict Source Routing, or Record Route specified; and

9. [**selection:** *[assignment: other default rules applied by the TOE]; no other rules*].

142. **FWL.8** The TOE shall be able to discard and log network packets according to the following rules:

    1. The TOE shall discard and be able to log network packets whose source address is equal to the address of the network interface through which the packet was received.

    2. The TOE shall discard and be able to log network packets whose source or destination address is a *link-local* address.

    3. The TOE shall discard and be able to log network packets whose source address does not belong to the network associated with the network interface through which the packet was received.

143. **FWL.9** The TOE shall process applicable stateful traffic filtering rules in an order defined by users with administrator privileges.

144. **FWL.10** The TOE shall deny packet flow if no matching rule is identified.

145. **FWL.11** The TOE shall allow users with administrator permissions to define a maximum number of half-open TCP connections. If the configured limit is reached, new connection attempts shall be rejected and the rejection event shall be [**selection**: *counted; logged*].