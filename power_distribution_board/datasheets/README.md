# Datasheets — power_distribution_board (rev C)

These are the datasheets for every part on both sheets: the root sheet and `brake_chopper.kicad_sch`.
All files were downloaded on 2026-12-15. Each file was checked to be a real PDF that names the part.

## Index (by reference designator)

| Refs | Part (MPN) | File |
|---|---|---|
| U1 | TI LM5164DDAR (100 V buck) | `TI_LM5164.pdf` |
| U2 | TI LM5069MM-1/NOPB (hot-swap) | `TI_LM5069.pdf` |
| U101 | TI TPS7A4001DGNT (12 V LDO) | `TI_TPS7A4001.pdf` |
| U102 | TI TL431BQDBZR (2.5 V ref) | `TI_TL431.pdf` |
| U103 | TI TL331IDBVR (comparator) | `TI_TL331.pdf` |
| U104 | TI UCC27517ADBVR (gate driver) | `TI_UCC27517A.pdf` |
| Q1, Q2 | Infineon IPB017N10N5LFATMA1 | `Infineon_IPB017N10N5LF.pdf` |
| Q101 | Infineon BSC070N10NS5ATMA1 | `Infineon_BSC070N10NS5.pdf` |
| Q3 | Diodes 2N7002-7-F | `Diodes_2N7002.pdf` |
| D2 | Diodes B3100-13-F | `Diodes_B370-B3100.pdf` |
| D3 | Diodes BZT52C12-7-F | `Diodes_BZT52C_series.pdf` |
| L1 | Bourns SRR1260-470M | `Bourns_SRR1260.pdf` |
| R1 | C&B RESI EBWM2512FL500S9 (0.5 mΩ shunt) | `RESI_EBWM2512.pdf` |
| R1 (alt) | Bourns CSS2H-2512R-L500F | `Bourns_CSS2H-2512_(R1_alternate).pdf` |
| R2–R14, R101–R103, R106–R110 | Yageo RC0603FR-07… / RC0805FR-07… | `Yageo_RC_L_series.pdf` |
| R104 | Panasonic ERA-8AEB204V (0.1 %) | `Panasonic_ERA-xA_thin_film.pdf` |
| R105 | Vishay TNPW06039K31BEEA (0.1 %) | `Vishay_TNPW_e3.pdf` |
| C7, C9, C15, C101, C109, C110 | KEMET C1210C225K1RACTU | `KEMET_C1210C225K1RACTU.pdf` |
| C12 | KEMET C0603C683K5RACTU | `KEMET_C0603C683K5RACTU.pdf` |
| C10 | Murata GRM188R72A104KA35D | `Murata_GRM188R72A104KA35.pdf` |
| C11 | Murata GRM188R71H223KA01D | `Murata_GRM188R71H223KA01.pdf` |
| C16 | Murata GRM188R71H222KA01D | `Murata_GRM188R71H222KA01.pdf` |
| C17 | Murata GRM188R71H332KA01D | `Murata_GRM188R71H332KA01.pdf` |
| C18 | Murata GRM1885C1H560JA01D | `Murata_GRM1885C1H560JA01.pdf` |
| C6, C14 | Murata GRM32ER71E226KE15L | `Murata_GRM32ER71E226KE15.pdf` ¹ |
| C103–C108 | Yageo CC0603KRX7R… | `Yageo_CC_X7R_6.3-50V.pdf` ¹ |
| F1 | Littelfuse 0881080.UR | `Littelfuse_881_series.pdf` |
| F2–F8 (holder) | Keystone 3568 | `Keystone_3568.pdf` |
| SW2 | Nidec Copal CHS-01TB | `NidecCopal_CHS_series.pdf` |
| J2 | Phoenix Contact 1715721 | `Phoenix_1715721.pdf` ¹ |
| J3–J9, J101 | Phoenix Contact 1711725 | `Phoenix_1711725.pdf` ¹ |
| J102 | JST S2B-PH-K-S | `JST_PH_series.pdf` |

¹ These are older revisions taken from distributor copies:
- Yageo CC X7R: V.8, 2011.
- Murata GRM32ER: one-page summary, 2013.
- Phoenix: Farnell copies, about 2016.

Before relying on a borderline rating, check it against the manufacturer's current revision.

## Still missing — download manually

These eight could not be fetched. The manufacturer sites block scripted downloads or time out. Open each link in a browser, use its Datasheet link, and save the file here.

| Refs | Part (MPN) | Where |
|---|---|---|
| C1–C5 | Panasonic EEU-FC2A101 | https://www.digikey.com/en/products/result?keywords=EEU-FC2A101 |
| C8 | Murata GRM31CR72A105KA01L | https://www.murata.com/en-us/products/productdetail?partno=GRM31CR72A105KA01%23 |
| C13 | Murata GRM188R71H104KA93D | https://www.murata.com/en-us/products/productdetail?partno=GRM188R71H104KA93%23 |
| C102 | Samsung CL32B106KBJNNNE | https://www.digikey.com/en/products/result?keywords=CL32B106KBJNNNE |
| D1, D102 | Littelfuse SMCJ58A | https://www.littelfuse.com/products/tvs-diodes/surface-mount/smcj |
| D101 | Nexperia PMEG100V100ELPD | https://www.nexperia.com/product/PMEG100V100ELPD |
| F2–F8 (fuse) | Littelfuse 0997010.WXN (MINI 58 V) | https://www.littelfuse.com/products/fuses-overcurrent-protection/fuses/automotive-fuses/blade-fuses-shunt/mini/997/0997010-wxn |
| J1, J10 | Würth 74650195 (M5 stud) | https://www.we-online.com/catalog/en/WP-THRBU_BLIND_HOLE |
