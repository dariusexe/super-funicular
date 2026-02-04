# 2. Product family description

## 2.1 Functionality {id=2.1}

6. The objective of network access control is to ensure that all devices connecting to an organisation's corporate networks comply with established security policies, including pre-admission policies, compliance with security policies implemented by the end user, and post-admission controls on the network resources that users and devices can access, in order to reduce the risk of viruses, sensitive information leaks, etc.

7. In this context, the basic security functions provided by this product family are as follows:

    * Preventing access to the network by entities that are not authorised or do not implement the required security policies.

    * Manage access to network resources based on permissions or roles defined in accordance with the established security policy.

## 2.2 Use cases

8. For this product family, a single use case is envisaged that will support multiple configurations, as it will be the security policies with which the device is configured that may vary and include more or fewer restrictions.

### 2.2.1. Use case 1– Network access control management

9. The access control device is located within the network architecture, at a layer prior to the organisation's services or networks for which access control is required.

10. The network access control process is divided into the following phases:

    * Authentication of the entity based on the policies established by the organisation. This task could be performed by the device itself or by an external service.

    * If the result of the authentication process is positive, the product verifies that the entity meets the security requirements established for the protection of network services.

    * Finally, if the above requirements have been successfully verified, access to network resources would be granted based on the privileges assigned to the user profile, which reside in a directory service.

11. Therefore, the data handled by the network access control system are:

    * Configuration files based on defined security policies.

    * The file objects with which it operates, which may have a different granularity than those used by the operating system. Thus, while the operating system focuses on working with fundamental objects such as files or interprocess communication interfaces, this type of product has the ability to work with higher-level abstractions that can be implemented as a combination of fundamental objects.

    * Recorded audit events.

12. Figure **1** Example of a network access control use case. Figure 1 shows an outline of the system architecture, which can be implemented by a single product with multiple capabilities or by a set of products.

![Diagram](repository/en/families/control_acceso/a1/img/esquema.jpg)

## 2.3 Use environment

13. These devices are generally used in large or medium-sized enterprises and in public sector networks, together with other complementary security measures,
as part of a defence-in-depth architecture that seeks to secure the communication environment.

14. For optimal security conditions when using these products, they must be integrated into an operational environment that meets the following conditions:

    * **Physical protection.** The device is protected by its operating environment and cannot be subject to physical attacks that could compromise its security or interfere with its proper operation.

    * **Reliable administration.** The administrator user will be a trusted member who looks after the best interests of the communications network's security. Therefore, it is assumed that this person will be highly trained and will have no malicious intent when managing these devices.

    * **Regular updates.** The administrator regularly updates the device's firmware or software with the latest security patches.

## 2.4 Delimitation of the scope of the device

15. These types of products come in the form of dedicated equipment (*Appliance: hardware* equipped with dedicated *firmware[^1]*) with the functionalities strictly necessary to fulfil their purpose and limited to the specific service they provide.

16. In addition, it is common for the machines and devices they protect to include installable software (agent) that controls the entities connected to the network.

17. Finally, in order to perform the device's control and administration functions, it is normal to include specific software with the product for installation on standard computer equipment.

18. If additional functionalities are offered beyond those defined in section [2.1](#2.1), these are outside the scope of this analysis and must be evaluated in accordance with the specific RFS applicable to such complementary functionalities.

## 2.5 Alignment with common criteria

19. The Common Criteria (CC) standard provides a common set of functional and assurance requirements for the evaluation of ICT (Information and Communication Technologies) products.

20. Within the scope of CC, security profiles are developed that define, for a domain or product category, a set of security objectives and requirements, both functional and evaluative, independent of implementation.

21. Products within this family must be certified in accordance with the Common Criteria standard. This certification must demonstrate the security problem defined in this document and include the fundamental security requirements set out in section [4](#4).

22. The Evaluation Assurance Level (EAL) with which the requirements for this family must be evaluated shall be:

    * **That determined by the protection profile** for those SFRs included in the required profiles when the products are certified against any of the profiles described above.

    * **EAL2 or higher** in cases where the product is not certified against any profile.

23. If any of the requirements indicated in section 4 are not included in the product security statement, but the product does implement that security function, a complementary STIC assessment may be carried out to verify compliance with those requirements.

[^1]: *Firmware* acts as the link between the instructions (*software*) that reach the device from outside and the various electronic parts (*hardware*).