# 4. Security problem {id=4}

## 4.1 Hypothesis about the execution environment {id=4.1}

22. Generally, these types of devices are found in large or medium-sized companies, as well as in public sector networks as part of a defence-in-depth architecture, with complementary measures in different layers of protection.

23. In order to use these devices under optimal security conditions, they must be integrated into a working environment that meets a series of minimum protection requirements:

    * {{ common_sections.hipotesis_entorno_ejecucion.usuarios_confiables_control_usuario_final }}

    > <u>Application note:</u> A **domain of use** is the defined environment within a system or infrastructure that establishes the permitted operating limits for users, defining which resources they can manage, which actions they can perform, and under what conditions. Therefore, any action outside the established domain of use should be understood as potentially malicious.

    <br/>

    > <u>Application note:</u> To ensure that the concept of domain of use applied in this document does not lead to misunderstanding, the following examples are provided:

    >1. **User with permissions and access to an API that is exploitable for buffer overflow and privilege escalation.** Within the domain of use, this user could modify permitted parameters and perform administrative tasks. However, if they exploit a buffer overflow vulnerability to execute arbitrary code and escalate privileges beyond what their permissions or domain of use allow, they would be acting maliciously. Nevertheless, the API would have a non-conformity regarding the detected vulnerability. Under no circumstances would this vulnerability be covered by the user's administrative permissions.

    >2. **User with privileged permissions to a dashboard with an exploitable RCE.** In this case, the authorised user with access to the control panel to monitor company data, within their domain of use, could view records, generate reports and configure parameters within the established limits. However, if this user exploits a remote code execution vulnerability to execute arbitrary commands on the server with elevated privileges, they would be acting maliciously outside their domain of use.


    * {{ common_sections.hipotesis_entorno_ejecucion.proteccion_fisica }}

    * {{ common_sections.hipotesis_entorno_ejecucion.actualizaciones_periodicas }}

    * {{ common_sections.hipotesis_entorno_ejecucion.proteccion_credenciales }}

    * {{ common_sections.hipotesis_entorno_ejecucion.plataforma_confiable }}

    * {{ common_sections.hipotesis_entorno_ejecucion.usuarios_confiables_control_plataforma }}

## 4.2 Sensitive assets to be protected {id=4.2}

24. Resources that need to be protected using this family of products include:

    * {{ common_sections.activos_a_proteger.acpss }}

    * {{ common_sections.activos_a_proteger.acpsc }}

    > <u>Application note:</u> The asset ‘private keys’ shall apply to the private keys used by the TOE to authenticate itself in communications.

    * {{ common_sections.activos_a_proteger.accomunicaciones }}

    > <u>Application note:</u> Authorised entities refer to components of the TOE, components of the operational environment, and users (both administrators and non-administrators) with access to the TOE as the end customer of the product.

## 4.3 Threats {id=4.3}

25. The main threats that this family of products aims to address are:

    * {{ common_sections.amenazas.a_noaut }}

    * {{ common_sections.amenazas.a_mitm }}

    * {{ common_sections.amenazas.a_man }}

    * {{ common_sections.amenazas.a_men }}


## 4.5 Traceability of threats and policies with security requirements {id=4.5}

27. The following table shows which Security Functions defined in sections [5](#5) and [6](#6) cover the threats defined in section [4.3](#4.3):

    |     | A.NOAUT | A.MITM | A.MAN | A.MEM | P.FILTRADO | P.AUDIT | P.UPDATE | P.PRIVILEGE |
    |-----|---------|--------|-------|-------|------------|---------|----------|-------------|
    | ADM | X       |        |       |       |            |         |          |             |
    | AIU | X       |        |       |       |            |         |          |             |
    | COM | X       | X      |       |       |            |         |          |             |
    | CIF | X       | X      |       |       |            |         | X        |             |
    | ACT |         |        |       |       |            |         | X        |             |
    | AUD |         |        |       |       |            | X       |          |             |
    | PSC | X       |        |       |       |            |         |          |             |
    | PRO |         |        | X     |       |            |         |          |             |
    | EXP |         |        |       | X     |            |         |          | X           |
    | FWL |         |        |       |       | X          |         |          |             |
    | STM |         |        |       |       |            | X       |          |             |
    | CERT| X       | X      |       |       |            |         |          |             |

> <u>Application note:</u> If the product transmits audit records to an authorised entity via a secure channel, P.AUDIT will also be fulfilled by the COM and CIF security functions. 
>
>Furthermore, if the product validates the certificate of the authorised entity, P.AUDIT will also be fulfilled by the CERT security function.