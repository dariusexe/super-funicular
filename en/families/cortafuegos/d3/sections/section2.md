# 2. Description of the product family {id=2}

## 2.1 Functionality {id=2.1}

6. The products associated with the Firewall family are designed to protect interconnections, primarily to allow, limit, encrypt and/or decrypt traffic to or from a network they protect based on a set of rules and other criteria established by an administrator user.

7. These devices interconnect two or more networks so that all communications between these networks pass through the firewall in order to examine each message and block those that do not meet the specified security criteria.

8. In this context, they provide the following basic security functions:

    * Protection against network traffic external to the network they protect by limiting incoming packets according to the policy applied.

    * Protection against internal attacks.

    * Restriction of external access for elements of the internal network. Only those devices or users specified in the policy applied are allowed to exit.

9. Protection can take place at different levels within the layers defined by the open systems interconnection model (ISO/IEC 7498-1)[^1] and, in particular, this document considers the network level (layer 3) and transport level (layer 4).

10. Products included in this family may offer other complementary functionalities (e.g., virtual private networks or proxies), which must comply with the RFS of the corresponding family.

## 2.2 Use cases {id=2.2}

11. Depending on the product features exploited and the purpose or context in which they are used, two use cases are considered for this product family, as defined below.

### 2.2.1. Use case 1 - Border device {id=2.2.1}

12. The device is located in an area where it protects a network from an external network, such as the Internet.

![Diagram](repository/en/families/cortafuegos/d3/img/esquema.jpg)
<p class=“description-center”>Figure 1 - Example of Use Case 1 - Border Device</p>

### 2.2.2. Use case 2 - Network segmentation {id=2.2.2}

13. The device is located in an area where it protects two internal networks from each other, i.e. it segments both networks and allows only authorised traffic to flow from one to the other. The main problem with this type of configuration will be controlling access between networks to limit it to only the desired devices.

![Diagram](repository/en/families/cortafuegos/d3/img/esquema.jpg)
<p class=“description-center”>Figure 2 – Example of Use Case 2: Network Segmentation</p>

## 2.3 Delimiting the scope of the device {id=2.3}

14. These types of products can come in different formats: **dedicated equipment** or **appliance** (hardware equipped with dedicated firmware and software), **virtual machine** (the hypervisor on which it runs will not be included in the scope), **software application** or **SaaS**, with the necessary functionalities to fulfil its purpose. If they offer additional functionalities to those defined in section [2.1](#2.1), these are outside the scope analysed and must be evaluated in accordance with the specific RFS applicable to such complementary functionalities.

[^1]: Open Systems Interconnection Model (ISO/IEC 7498-1) is a reference model for layered network architecture protocols created by the International Organisation for Standardisation (ISO) and the International Electrotechnical Commission (IEC).