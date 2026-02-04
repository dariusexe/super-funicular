# 8. Annex ii: Traceability with common criteria {id=8}

147. This annex traces the equivalence between the Fundamental Security Requirements defined in sections [5] and [6] and the SFRs of the Protection profiles *Collaborative Protection Profile for Network Devices v3.0, Collaborative Protection Profile for Network Devices v2.2e [^10] Collaborative Protection Profile Module for Stateful Traffic Filter Firewall[^11] and Functional Package for Secure Shell (SSH)[^12].*

148. To achieve this traceability, the following table should be taken into account:

|RFS Anexo D3 | SFR Collaborative Protection Profile for Network Devices v3.0 | SFR Collaborative Protection Profile for Network Devices v2.2e | SFR Collaborative Protection Profile Module for Stateful Traffic Filter Firewall | Functional Package for Secure Shell (SSH)|
|----|----|----|----|----|
|ADM.1 | FMT_SMR.2 | FMT_SMR.2 | | |
|ADM.2M/FW | FMT_SMF.1 | FMT_SMF.1 | FFW_RUL_EXT.1.2 | |
|ADM.2A/FW | FMT_SMF.1 | FMT_MOF.1/Services FMT_MOF.1/AutoUpdate FMT_MTD.1/CryptoKeys | FMT_SMF.1 FMT_MOF.1/Services FMT_MOF.1/AutoUpdate FMT_MTD.1/CryptoKeys | FFW_RUL_EXT.1.2 | |
|ADM.3 | FMT_MTD.1.1/CoreData | FMT_MTD.1.1/CoreData | | |
|IAU.1M | FIA_UIA_EXT.1 | FIA_UIA_EXT.1 | | |
|IAU.1A | | | | |
|IUA.2M | FIA_AFL.1 | FIA_AFL.1 | | |
|IAU.2A | | | | |
|IAU.3 | FIA_PMG_EXT.1.1 | FIA_PMG_EXT.1 | | |
|IAU.4 | FTA_SSL_EXT.1 | FTA_SSL_EXT.1 | | |
| | FTA_SSL.3.1 | FTA_SSL.3 | | |
|IAU.5 | | | | |
|IAU.6 | FTA_SSL.4 | FTA_SSL.4 | | |
|COM.1 | FTP_ITC.1.1 FCS_DTLSC_EXT.1.1 FCS_DTLSC_EXT.1.4 FCS_DTLSS_EXT.1.1 FCS_DTLSS_EXT.1.4 FCS_TLSC_EXT.1.1 FCS_TLSC_EXT.1.4 FCS_TLSS_EXT.1.1 FCS_TLSS_EXT.1.3 FCS_IPSEC_EXT.1.4 FCS_IPSEC_EXT.1.6 FCS_IPSEC_EXT.1.11 FCS_IPSEC_EXT.1.13 | FTP_ITC.1.1 FCS_DTLSC_EXT.1.1 FCS_DTLSC_EXT.1.4 FCS_DTLSS_EXT.1.1 FCS_DTLSS_EXT.1.4 FCS_TLSC_EXT.1.1 FCS_TLSC_EXT.1.4 FCS_TLSS_EXT.1.1 FCS_TLSS_EXT.1.3 FCS_IPSEC_EXT.1.4 FCS_IPSEC_EXT.1.6 FCS_IPSEC_EXT.1.11 FCS_IPSEC_EXT.1.13 | | FCS_SSH_EXT.1.4 FCS_SSH_EXT.1.5 FCS_SSH_EXT.1.6|
|COM.2| FTP_ITC.1.2 FTP_ITC.1.3| FTP_ITC.1.2 FTP_ITC.1.3| | |
|COM.3| FCS_DTLSS_EXT.1.3 FCS_TLSS_EXT.1.2| FCS_DTLSS_EXT.1.3 FCS_TLSS_EXT.1.2| | |
|COM.4| FTP_TRP.1/Admin FCS_DTLSC_EXT.1.1 FCS_DTLSC_EXT.1.4 FCS_DTLSS_EXT.1.1 FCS_DTLSS_EXT.1.4 FCS_TLSC_EXT.1.1 FCS_TLSC_EXT.1.4 FCS_TLSS_EXT.1.1 FCS_TLSS_EXT.1.3 FCS_IPSEC_EXT.1.4 FCS_IPSEC_EXT.1.6 FCS_IPSEC_EXT.1.11 FCS_IPSEC_EXT.1.13 | FTP_TRP.1/Admin FCS_DTLSC_EXT.1.1 FCS_DTLSC_EXT.1.4 FCS_DTLSS_EXT.1.1 FCS_DTLSS_EXT.1.4 FCS_TLSC_EXT.1.1 FCS_TLSC_EXT.1.4 FCS_TLSS_EXT.1.1 FCS_TLSS_EXT.1.3 FCS_IPSEC_EXT.1.4 FCS_IPSEC_EXT.1.6 FCS_IPSEC_EXT.1.11 FCS_IPSEC_EXT.1.13 | | FCS_SSH_EXT.1.4 FCS_SSH_EXT.1.5 FCS_SSH_EXT.1.6|
|COM.DTLSC.1| FCS_DTLSC_EXT.1.2| FCS_DTLSC_EXT.1.2| | |
|COM.DTLSC.2| FCS_DTLSC_EXT.1.3| FCS_DTLSC_EXT.1.3| | |
|COM.DTLSC.3| FCS_DTLSC_EXT.1.7| | | |
|COM.DTLSC.4| FCS_DTLSC_EXT.1.8| | | |
|COM.DTLSC.5| FCS_DTLSC_EXT.1.9| | | |
|COM.DTLSC.6| FCS_DTLSC_EXT.1.10| FCS_DTLSC_EXT.2.2| | |
|COM.DTLSC.7| FCS_DTLSC_EXT.1.12| FCS_DTLSC_EXT.2.3| | |
|COM.DTLSC.8| FCS_DTLSC_EXT.2.1| FCS_DTLSC_EXT.2.1| | |
|COM.DTLSS.1| FCS_DTLSS_EXT.1.1| FCS_DTLSS_EXT.1.2| | |
|COM.DTLSS.2| FCS_DTLSS_EXT.1.2| | | |
|COM.DTLSS.3| FCS_DTLSS_EXT.1.3| | | |
|COM.DTLSS.4| FCS_DTLSS_EXT.1.5| FCS_DTLSS_EXT.1.5| | |
|COM.DTLSS.5| FCS_DTLSS_EXT.1.6| FCS_DTLSS_EXT.1.6| | |
|COM.DTLSS.6| FCS_DTLSS_EXT.1.7| FCS_DTLSS_EXT.1.7| | |
|COM.DTLSS.7| FCS_DTLSS_EXT.1.9| | | |
|COM.DTLSS.8| FCS_DTLSS_EXT.1.10| | | |
|COM.DTLSS.9| FCS_DTLSS_EXT.1.11| | | |
|COM.DTLSS.10| FCS_DTLSS_EXT.2.1| FCS_DTLSS_EXT.2.1| | |
|COM.DTLSS.11| FCS_DTLSS_EXT.2.2| FCS_DTLSS_EXT.2.2| | |
|COM.DTLSS.12| FCS_DTLSS_EXT.2.3| FCS_DTLSS_EXT.2.3| | |
|COM.TLSC.1| FCS_TLSC_EXT.1.2| FCS_TLSC_EXT.1.2| | |
|COM.TLSC.2| FCS_TLSC_EXT.1.3| FCS_TLSC_EXT.1.3| | |
|COM.TLSC.3| FCS_TLSC_EXT.1.7| | | |
|COM.TLSC.4| FCS_TLSC_EXT.1.8| | | |
|COM.TLSC.5| FCS_TLSC_EXT.1.9| | | |
|COM.TLSC.6| FCS_TLSC_EXT.2.1| FCS_TLSC_EXT.2.1| | |
|COM.TLSS.1| FCS_TLSS_EXT.1.1| FCS_TLSS_EXT.1.2| | |
|COM.TLSS.3| FCS_TLSS_EXT.1.2| | | |
|COM.TLSS.4| FCS_TLSS_EXT.1.4| FCS_TLSS_EXT.1.4| | |
|COM.TLSS.5| FCS_TLSS_EXT.1.6| | | |
|COM.TLSS.6| FCS_TLSS_EXT.1.7| | | |
|COM.TLSS.7| FCS_TLSS_EXT.1.8| | | |
|COM.TLSS.8| FCS_TLSS_EXT.2.1| FCS_TLSS_EXT.2.1| | |
|COM.TLSS.9| FCS_TLSS_EXT.2.2| FCS_TLSS_EXT.2.2| | |
|COM.TLSS.10| FCS_TLSS_EXT.2.3| FCS_TLSS_EXT.2.3| | |
|COM.NTP.1| FCS_NTP_EXT.1.1| FCS_NTP_EXT.1.1| | |
|COM.NTP.2| FCS_NTP_EXT.1.2| FCS_NTP_EXT.1.2| | |
|COM.NTP.3| FCS_NTP_EXT.1.3| FCS_NTP_EXT.1.3| | |
|COM.NTP.4| FCS_NTP_EXT.1.4| FCS_NTP_EXT.1.4| | |
|CIF.1| | | | |
|ACT.1| FPT_TUD_EXT.1.1 FPT_TUD_EXT.1.2| FPT_TUD_EXT.1.1 FPT_TUD_EXT.1.2| | |
|ACT.2M| FPT_TUD_EXT.1.3| FPT_TUD_EXT.1.3| | |
|ACT.2A| FPT_TUD_EXT.1.1| FPT_TUD_EXT.1.1| | |
|ACT.3| FMT_MOF.1/ManualUpdate| FMT_MOF.1/ManualUpdate| | |
|ACT.4| | | | |
|ACT.5| | | | |
|AUD.1/M| FAU_GEN.1.1| FAU_GEN.1.1 FAU_GEN.1.1| | |
|AUD.1/A| FAU_GEN.1.1| FAU_GEN.1.1 FAU_GEN.1.1| | |
|AUD.2| FAU_GEN.1.2 FAU_GEN.2| FAU_GEN.1.2 FAU_GEN.2| | |
|AUD.3| FAU_STG.1| FAU_STG.1| | |
|AUD.4| FAU_STG_EXT.1.1 FAU_STG_EXT.1.2| FAU_STG_EXT.1.1 FAU_STG_EXT.1.2| | |
|AUD.5| FAU_STG_EXT.1.4 FAU_STG_EXT.1.5| FAU_STG_EXT.1.3| | |
|PSC.1| FPT_SKP_EXT.1| FPT_SKP_EXT.1| | |
| |FPT_APW_EXT.1| FPT_APW_EXT.1| | |
|PRO.1| FPT_TST_EXT.1| FPT_TST_EXT.1| | |
|EXP.1| | | | |
|EXP.2| | | | |
|STM.1| FPT_STM_EXT.1.1| FPT_STM_EXT.1.1| | |
|STM.2| FPT_STM_EXT.1.2| FPT_STM_EXT.1.2| | |
|CERT.1| FIA_X509_EXT.1.1/Rev| FIA_X509_EXT.1.1/Rev| | |
|CERT.2| FIA_X509_EXT.1.2/Rev| FIA_X509_EXT.1.2/Rev| | |
|CERT.3| FIA_X509_EXT.2.1| FIA_X509_EXT.2.1| | |
|CERT.4| FIA_X509_EXT.2.2| FIA_X509_EXT.2.2| | |
|CERT.5| FIA_X509_EXT.3.1| FIA_X509_EXT.3.1| | |
|CERT.6| FIA_X509_EXT.3.2| FIA_X509_EXT.3.2| | |
|FWL.1| | |FFW_RUL_EXT.1.1| |
|FWL.2| | |FFW_RUL_EXT.1.2| |
|FWL.3| | |FFW_RUL_EXT.1.3| |
|FWL.4| | |FFW_RUL_EXT.1.4| |
|FWL.5| | |FDP_RIP.2| |
|FWL.6| | |FFW_RUL_EXT.1.5| |
|FWL.7| | |FFW_RUL_EXT.1.6| |
|FWL.8| | |FFW_RUL_EXT.1.7| |
|FWL.9| | |FFW_RUL_EXT.1.8| |
|FWL.10| | |FFW_RUL_EXT.1.9| |
|FWL.11| | |FFW_RUL_EXT.1.10| |

[^9]: <https://www.commoncriteriaportal.org/nfs/ccpfiles/files/ppfiles/NDcPP_v3_0e.pdf>
[^10]: <https://www.commoncriteriaportal.org/nfs/ccpfiles/files/ppfiles/CPP_ND_V2.2E.pdf>
[^11]: <https://www.commoncriteriaportal.org/files/ppfiles/MOD_CPP_FW_V1.3.pdf>
[^12]: <https://www.commoncriteriaportal.org/nfs/ccpfiles/files/ppfiles/pkg_ssh_v1.0.pdf>