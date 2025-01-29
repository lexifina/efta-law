# Case 91959: College Decision 007/25/COL - Norway - Decision on the algorithms methodology

Case No: 91959

Document No: 1509509

Decision No: 007/25/COL

EFTA SURVEILLANCE AUTHORITY DECISION of 29 January 2025 on the price coupling algorithm, the continuous trading matching algorithm and the intraday auction algorithm, including the common sets of requirements for Norway

THE EFTA SURVEILLANCE AUTHORITY,

Having regard to:

the Agreement on the European Economic Area[1] (‘the EEA Agreement’), in particular to Article 24 and Annex IV thereof, the Act referred to at point 47 of Annex IV to the EEA Agreement:

Regulation (EC) No 713/2009 of the European Parliament and of the Council of 13 July 2009 establishing an Agency for the Cooperation of Energy Regulators (‘the ACER Regulation’),[2] and in particular Article 8 thereof, as adapted to the EEA Agreement,[3] the procedure referred to at point 47(d) of Annex IV to the EEA Agreement, the Act referred to at point 49 of Annex IV to the EEA Agreement:

Commission Regulation (EU) 2015/1222 of 24 July 2015 establishing a guideline on capacity allocation and congestion management (‘the CACM Regulation’),[4] and in particular Articles 9(6)(g), 37(1) and 37(5) thereof, as adapted to the EEA Agreement,[5]

Whereas:

1 INTRODUCTION

(1) The CACM Regulation lays down a range of requirements for cross-zonal capacity allocation and congestion management in the day-ahead and intraday markets in electricity. These requirements also include specific provisions for the development and maintenance of a price coupling algorithm and of a continuous trading matching

1 OJ L 1, 3.1.1994, p. 3.

2 OJ L 211, 14.8.2009, p. 1.

3 Decision of the EEA Joint Committee No. 93/2017 of 5 May 2017.

4 OJ L 197, 25.7.2015, p. 24.

5 Decision of the EEA Joint Committee No. 204/2020 of 11 December 2020.

Avenue des Arts 19H, 1000 Brussels, tel: +32 2 286 18 11, www.eftasurv.int algorithm for the single day-ahead coupling (‘SDAC’) and for the single intraday coupling (‘SIDC’), in accordance with Chapters 4 to 6 of the CACM Regulation.

(2) Pursuant to Articles 9(1), 9(6)(g), 37(1) and 37(5) of the CACM Regulation, all nominated electricity market operators (‘NEMOs’) are required to develop, in cooperation with all transmission system operators (‘TSOs’), a proposal for the price coupling algorithm and for the continuous trading matching algorithm.

(3) Norway is part of the internal electricity market through the EEA Agreement. The objective of the EEA Agreement is to create a homogeneous European Economic Area (‘EEA’). Relevant EU legislation for the internal electricity market is incorporated into the EEA Agreement so that it applies throughout the whole EEA, ensuring uniform application of laws relating to this market and thus ensuring a level playing field throughout the EEA. Upon incorporation of the EU legislation into the EEA Agreement, Norway has the obligation to implement the acquis covered by this legislation.

(4) The CACM Regulation was incorporated into the EEA Agreement by Decision of the EEA Joint Committee No. 204/2020, which entered into force on 31 July 2021.[6] It is therefore appropriate to apply for Norway the CACM Regulation’s requirements on the price coupling algorithm and the continuous trading matching algorithm.

(5) The present Decision follows from the request of the Norwegian regulatory authority (‘NVE-RME’) that the EFTA Surveillance Authority (‘the Authority’) adopts a decision for Norway on the proposal for a methodology for the price coupling algorithm, the continuous trading matching algorithm and the intraday auction algorithm, including the common sets of requirements (‘the Algorithm methodology’), in accordance with Articles 37(1) and (5) of the CACM Regulation, submitted by the NEMOs in Norway, namely Nord Pool European Market Coupling Operator AS and EPEX SPOT SE (‘the Norwegian NEMOs’) to NVE-RME (‘the Proposal’).

(6) The present Decision includes the following annexes:

Annex I to Decision No. 007/25/COL of 29 January 2025 on the price coupling algorithm, the continuous trading matching algorithm and the intraday auction algorithm, including the common set of requirements for Norway in accordance with Article 37(5) of Commission Regulation (EU) 2015/1222 of 24 July 2015 establishing a guideline on capacity allocation and congestion management, determining the methodology for the price coupling algorithm, the continuous trading matching algorithm and the intraday auction algorithm and incorporating a common set of requirements for Norway, as amended and approved by the EFTA Surveillance Authority (Document No. 1509512).

Annex II to Decision No. 007/25/COL of 29 January 2025 on the price coupling algorithm, the continuous trading matching algorithm and the intraday auction algorithm, including the common set of requirements for Norway, determining Annex 1 to the Algorithm methodology for Norway: common set of requirements for the price coupling algorithm, as amended and approved by the EFTA Surveillance Authority (Document No. 1509606).

6 The CACM Regulation was made binding in the internal legal order in Norway through national measures, which entered into force on 1 August 2021.

Annex III to Decision No. 007/25/COL of 29 January 2025 on the price coupling algorithm, the continuous trading matching algorithm and the intraday auction algorithm, including the common set of requirements for Norway, determining Annex 2 to the Algorithm methodology for Norway: common set of requirements for the continuous trading matching algorithm and the intraday auction algorithm, as amended and approved by the EFTA Surveillance Authority (Document No. 1509605).

Annex IV to Decision No. 007/25/COL of 29 January 2025 on the price coupling algorithm, the continuous trading matching algorithm and the intraday auction algorithm, including the common set of requirements for Norway, determining Annex 3 to the Algorithm methodology for Norway: algorithm monitoring methodology for single day-ahead coupling, as amended and approved by the EFTA Surveillance Authority (Document No. 1509607).

Annex V to Decision No. 007/25/COL of 29 January 2025 on the price coupling algorithm, the continuous trading matching algorithm and the intraday auction algorithm, including the common set of requirements for Norway, determining Annex 4 to the Algorithm methodology for Norway: algorithm monitoring methodology for single intraday coupling, as amended and approved by the EFTA Surveillance Authority (Document No. 1509611).

For information purposes only, the Authority’s Decision is accompanied by texts providing track-changed versions of the Proposal, reflecting the Authority’s amendments (Documents No. 1509564, 1509604, 1509610, 1509608 and 1509609).

2 PROCEDURE

(7) On 19 November 2021 and 24 November 2023, the Norwegian NEMOs submitted to NVE-RME the Proposal for the determination of the Algorithm methodology.

(8) NVE-RME requested on 27 March 2024 (Documents No. 1446882, 1446889, 1446890, 1446891, 1446904 and 1463130[7])[8] the Authority to decide on the Proposal in accordance with point 47 of Annex IV to the EEA Agreement, in particular the adaptations set out in paragraph (d) thereof for the application of Article 8(1)(b) of the ACER Regulation, as incorporated into the EEA Agreement by Decision of the EEA Joint Committee No. 93/2017, and Article 9(11) of the CACM Regulation, as incorporated into the EEA Agreement by Decision of the EEA Joint Committee No.

204/2020 of 11 December 2020 and having regard in particular to paragraph (9) of the preamble thereof.

(9) On 13 June 2024, the Authority requested the European Union Agency for the Cooperation of Energy Regulators (‘ACER’) to prepare a draft for the Authority’s decision on the Proposal in accordance with point 47(d)(iv) of Annex IV to the EEA Agreement (Document No. 1454396).

7 Document shared by email of 27 May 2024.

8 NVE-RME’s submission contained two additional documents falling under the scope of another methodology under the CACM Regulation (Documents No. 1446906 and 1446907), which were therefore not taken into account by the Authority for the present Decision.

(10) On 4 October 2024, ACER provided the Authority with a draft for the Authority’s decision on the Proposal, in accordance with point 47(d)(iv) of Annex IV to the EEA Agreement.[9]

(11) On 20 December 2024, the Authority invited NVE-RME to express its views on the Authority’s preliminary decision, in accordance with point 47(d)(iv) of Annex IV to the EEA Agreement (Documents No. 1508206, 1508214, 1508213, 1508210, 1508208, 1508209, 1508211, 1508205, 1508215 and 1508207).

(12) On 8 January 2025, NVE-RME shared its views on the Authority’s preliminary decision (Document No. 1509354). These views are summarised in section 5 of this Decision.

(13) This Decision is issued following the Authority’s review and amendment of the Proposal, in cooperation with ACER. Annexes I, II, III, IV and V to this Decision determine for Norway the Algorithm methodology, including the common sets of requirements for the price coupling algorithm, the continuous trading matching algorithm and the intraday auction algorithm, and the monitoring methodologies for SDAC and for SIDC, pursuant to Articles 37(1) and 37(5) of the CACM Regulation, as amended and approved by the Authority.

(14) The Authority’s Decision determines the Algorithm methodology solely for Norway.

(15) For the purposes of the present Decision, it is relevant to note that the Norwegian NEMOs informally cooperated with the NEMOs in the EU for the development of the Algorithm methodology which is the subject of the present Decision.

(16) The Algorithm methodology was established for the EU through three ACER Decisions, namely Decisions No. 08/2018,[10] 04/2020[11] and 11/2024,[12] the two latter

9 Documents No. 1488166, 1488168, 1488169, 1488170, 1488171, 1488172, 1488173, 1488174, 1488175, 1488176, 1488177, 1488178, 1488179, 1488180, 1488181, 1488182, 1488183, 1488184, 1488185, 1488186, 1488187, 1488189, 1488190, 1488191, 1488192, 1488193, 1488194, 1488195, 1488196, 1488197, 1488198, 1488199, 1488200, 1488201, 1488202, 1488203, 1488204, 1488206, 1488207, 1488208, 1488209, 1488210, 1488211, 1488212, 1488213, 1488214, 1488215, 1488216, 1488217, 1488218, 1488219, 1488220, 1488221, 1488222, 1488223, 1488224, 1488225, 1488226, 1488227, 1488228 and 1488229.

10 ACER Decision No. 08/2018 of 26 July 2018 on the nominated electricity market operators’ proposal for the price coupling algorithm and for the continuous trading matching algorithm, also incorporating TSOs and NEMO proposals for a common set of requirements. The decision is available under this link: https://acer.europa.eu/sites/default/files/documents/Individual%20Decisions/ACER%20Decision% 2008-

2018%20on%20the%20NEMOs%20proposal%20on%20DA%20and%20ID%20Algorithms_0.pdf. Annex I to ACER Decision No. 08/2018 is available under this link: https://acer.europa.eu/sites/default/files/documents/Individual%20Decisions_annex/Annex%2520I %2520-%2520ACER%2520Decision%2520on%2520algorithm%2520methodology_0.pdf. 11 ACER Decision No. 04/2020 of 30 January 2020 on the nominated electricity market operators’ proposal for the price coupling algorithm and for the continuous trading matching algorithm, also incorporating TSOs and NEMO proposals for a common set of requirements. The decision is available under this link: https://acer.europa.eu/sites/default/files/documents/Individual%20Decisions/ACER%20Decision% 2004-2020%20on%20Algorithm%20methodology_1.pdf. Annex I to ACER Decision No. 04/2020 is available under this link: https://acer.europa.eu/sites/default/files/documents/Individual%20Decisions_annex/ACER%2520D ecision%2520on%2520Algorithm%2520-%2520Annex%2520I%2520-

%2520Algorithm%2520methodology_1.pdf.

12 ACER Decision No. 11/2024 of 23 September 2024 on amendments to the price coupling algorithm and the continuous trading matching algorithm, including the common set of requirements. decisions amending the first one. The Proposal, received by the Authority from NVE-RME, corresponds to the consolidated Algorithm methodology as set by ACER Decisions No. 08/2018 and 04/2020, including in track changes proposed amendments upon which ACER decided for the EU by Decision No. 11/2024.

(17) The proposals subject to ACER Decisions No. 08/2018, 04/2020 and 11/2024 were published for public consultation by the ‘All NEMO Committee’, in which the Norwegian NEMOs are members. The public consultations respectively took place from 3 November 2016 to 2 December 2016, 3 June 2019 to 2 July 2019 and 31 July 2023 to 25 September 2023.

(18) ACER, when taking its Decisions No. 08/2018, 04/2020 and 11/2024 for the EU, held numerous dialogues and exchanges with relevant EEA NEMOs, TSOs and national regulatory authorities. The dialogues and exchanges, as well as the public consultation organised by NEMOs when developing the proposals for the EU, are documented in detail in ACER’s Decisions No. 08/2018, 04/2020 and 11/2024.

3 THE AUTHORITY’S COMPETENCE TO DECIDE ON THE PROPOSAL

(19) In accordance with point 47(d)(i) of Annex IV to the EEA Agreement, adapting Article 8 of the ACER Regulation, in cases involving one or more EFTA State(s), the Authority is to adopt a decision addressed to the national regulatory authorities of the concerned EFTA State(s), where ACER is competent on the EU side.

(20) On 27 March 2024, NVE-RME referred the Proposal to the Authority for a decision in accordance with point 47(d)(i) of Annex IV to the EEA Agreement, adapting Article 8(1)(b) of the ACER Regulation.

(21) The Proposal’s content falls within the scope of Article 37 of the CACM Regulation.

The CACM Regulation was incorporated at point 49 of Annex IV to the EEA Agreement by Decision of the EEA Joint Committee No. 204/2020, which entered into force on 31 July 2021.

(22) Following the incorporation of the CACM Regulation into the EEA Agreement, the Algorithm methodology involves one EFTA State, namely Norway. In the EU, the Algorithm methodology has been determined by ACER through binding decisions.

(23) Consequently, it is the Authority’s competence to adopt a decision addressed to NVE-RME to determine the Algorithm methodology for Norway.

4 SUMMARY OF THE PROPOSAL

(24) The Proposal consists of the following:

(a) The ‘Whereas’ section and Articles 1 and 2, which include general provisions, the scope of application and the definitions;

(b) Articles 3 to 6, which include the summary of the algorithm requirements, the provisions on the price coupling algorithm, the continuous trading matching

The decision is available under this link: https://acer.europa.eu/sites/default/files/documents/Individual%20Decisions/ACER_Decision_11-2024_Algorithm_Methodology.pdf. Annex I to ACER Decision No. 11/2024 is available under this link:

https://acer.europa.eu/sites/default/files/documents/Individual%20Decisions_annex/ACER_Decisio n_11-2024_Annex_I.pdf.

algorithm and the intraday auction algorithm including the timelines for the implementation of specific requirements;

(c) Articles 7 to 9, which include provisions on the concept of usage of products and functionalities of the algorithms, on the monitoring of the algorithm performance and on the reporting of scalability;

(d) Articles 10 and 11, which include provisions on the planning of changes and research and development activities;

(e) Article 12, which determines corrective measures to be used in the case of an algorithm’s performance degradation;

(f) Articles 13 to 18, which include provisions describing the management of change process of the algorithms;

(g) Article 19, which includes provisions on the decision-making process of all NEMOs and TSOs including on the implementation of requests for change;

(h) Articles 20 to 21, which include provisions on publishing, reporting, transparency and access to data by regulatory authorities;

(i) Article 22, which includes provisions on language;

(j) Annexes 1 and 2, which include the common set of requirements for the day-ahead and intraday timeframes; and

(k) Annexes 3 and 4, which include the algorithm monitoring methodologies for the day-ahead and intraday timeframes.

5 OBSERVATIONS RECEIVED BY THE AUTHORITY

(25) NVE-RME shared the following observations on the Authority’s preliminary decision.

(26) NVE-RME observed that the Authority’s preliminary decision complies with Article 37 of the CACM Regulation. It noted that the methodology covers principles and requirements that are relevant for the algorithms used in the SDAC, for intraday auctions and for continuous intraday trading, that it encompasses requirements for functionality and monitoring of the performance of the algorithms, concrete deadlines for delivery of market results as well as details on considerations regarding constraints between bidding zones. NVE-RME considered that, in this way, the methodology enables efficient algorithms for trading in the electricity markets.

(27) NVE-RME further indicated that the methodology outlines principles for handling requests for changes to the algorithms used in day-ahead and/or intraday markets, and that the Algorithm methodology supports future development of co-optimisation within the SDAC algorithm in order to further enhance efficient allocation of capacity. Although the methodology does not include a specific timeline for the implementation of co-optimisation, NVE-RME considered the details of the methodology to be sufficient, considering the current early stage of the R&D for co-optimisation.

(28) NVE-RME observed that, altogether, the methodology contributes to the integration of electricity markets in accordance with the objectives set out in Article 3 of the CACM Regulation. NVE-RME welcomed the adaptations made by the Authority to reflect the relevant legal framework of the CACM Regulation and the Third Energy Package, as incorporated into the EEA Agreement. NVE-RME considered that these adaptations are necessary and appropriate to ensure a homogeneous approach, such approach being essential to ensure the functioning of the internal market.

(29) NVE-RME considered that the content of the preliminary decision falls within the scope of Article 37 of the CACM Regulation, and that this latter Regulation and Regulation (EC) No 714/2009 of 13 July 2009 on conditions for access to the network for cross-border exchanges in electricity (‘Electricity Regulation’)[13] provide the relevant framework for the determination of the Algorithm methodology for Norway.

(30) NVE-RME noted that in Articles 4(17) and 5(15) of the draft methodology annexed to the Authority’s preliminary decision (Annex I) and as outlined in recital (60) of the preliminary decision, the timeframe for the delivery of the amended functionalities for the calculation of scheduled exchanges in case of amendment to the methodologies for calculating scheduled exchanges for the day-ahead and intraday timeframes for Norway is aligned on the timeframe for such amendments for the EU. In case of amendments to the methodologies for calculating scheduled exchanges for the day-ahead and/or intraday timeframes for Norway, the delivery of the amended functionality for the calculation of scheduled exchanges shall be postponed until 12 months after the approval of the corresponding amended methodologies for calculating scheduled exchanges for the intraday timeframe for the EU.

(31) NVE-RME observed that the alignment entails that the timeframe of 12 months for Norway refers to the approval of the corresponding amended methodology for the EU, implying that the period of postponement might not be exactly 12 months from the date the decision is taken for Norway. However, as the Norwegian NEMOs are also operating within the EU and in that regard have to adhere to the timeframe for the EU, NVE-RME considered that the practical consequences of the alignment are limited. Furthermore, bearing in mind the need to ensure homogeneity across the EEA, NVE-RME considered that the alignment on the timeframe for the EU was appropriate.

6 ASSESSMENT OF THE PROPOSAL

6.1. Legal framework

6.1.1. CACM Regulation

(32) According to Article 7(1)(b) of the CACM Regulation, NEMOs are responsible for establishing collectively the requirements for the single day-ahead and intraday coupling, the requirements for the market coupling operator (‘MCO’) functions and the price coupling algorithm with respect to all matters related to electricity market functioning in accordance with Articles 7(2), 36 and 37 of the CACM Regulation.

(33) According to Article 7(2) of the CACM Regulation, NEMOs have to carry out the MCO functions jointly with other NEMOs and those functions need to include the following:

(i) developing and maintaining the algorithms, systems and procedures for single day-ahead and intraday coupling in accordance with Articles 36 and 51 of the CACM Regulation; (ii) processing input data on cross-zonal capacity and allocation constraints provided by coordinated capacity calculators in accordance with Articles 46 and 58 of the CACM Regulation; (iii) operating the price coupling and continuous trading matching algorithms in accordance with Articles 48 and 60 of the CACM Regulation; and (iv) validating and sending single day-ahead and intraday coupling results to the NEMOs in accordance with Articles 48 and 60 of the CACM Regulation.

13 OJ L 211, 14.8.2009, p. 15, as incorporated into point 20 of Annex IV to the EEA Agreement by Decision of the EEA Joint Committee No. 93/2017 of 5 May 2017.

(34) According to Articles 8(1), 8(2)(a) and (b) of the CACM Regulation, all TSOs in EEA States electrically connected to another EEA State must participate in the single day-ahead and intraday coupling and jointly establish the TSOs’ requirements for the price coupling and continuous trading matching algorithms for all aspects related to capacity allocation in accordance with Article 37(1)(a) of the CACM Regulation, and jointly validate the matching algorithms against the above mentioned requirements in accordance with Article 37(4) of the CACM Regulation.

(35) Article 9(6)(g) of the CACM Regulation requires the algorithm proposal according to Article 37(5) of the CACM Regulation, including the TSOs’ and NEMOs' sets of requirements for algorithm development in accordance with Article 37(1) of the CACM Regulation, to be approved by all regulatory authorities.

(36) According to Articles 36(1) and 36(2) of the CACM Regulation, all NEMOs must develop, maintain and operate a price coupling algorithm and a continuous trading matching algorithm. They must ensure that the price coupling algorithm and the continuous trading matching algorithm meet the requirements provided for, respectively, in Articles 39 and 52 of the CACM Regulation.

(37) According to Article 36(4) of the CACM Regulation, where possible, NEMOs must use already agreed solutions efficiently to implement the objectives of the CACM Regulation.

(38) According to Article 37(1) of the CACM Regulation, by eight months after the entry into force of the CACM Regulation, (i) all TSOs need jointly to provide all NEMOs with a proposal for a common set of requirements for efficient capacity allocation to enable the development of the price coupling algorithm and of the continuous trading matching algorithm, where these requirements are to specify the functionalities and the performance, including the deadlines for the delivery of single day-ahead and intraday coupling results and the details of the cross-zonal capacity and allocation constraints to be respected; and (ii) all NEMOs need jointly to propose a common set of requirements for efficient matching to enable the development of the price coupling algorithm and of the continuous trading matching algorithm.

(39) According to Article 37(2) of the CACM Regulation, no later than three months after the submission of the TSOs’ and NEMOs’ proposals for a common set of requirements mentioned above, all NEMOs must develop a proposal for the algorithms in accordance with the TSOs’ and NEMOs’ proposals for a common set of requirements. This proposal is to indicate the time limit for the submission of the received orders by NEMOs required to perform the MCO functions in accordance with Article 7(1)(b) of the CACM Regulation.

(40) According to Article 37(3) of the CACM Regulation, the all NEMOs’ proposal mentioned above has to be submitted to all TSOs. If additional time is required to prepare this proposal, all NEMOs must work together supported by all TSOs for a period of not more than two months to ensure that the proposal complies with Articles 37(1) and 37(2) of the CACM Regulation.

(41) According to Article 37(4) of the CACM Regulation, the proposals referred to in Articles 37(1) and 37(2) of the CACM Regulation are to be subject to consultation in accordance with Article 12 of the CACM Regulation.

(42) According to Article 37(5) of the CACM Regulation, all NEMOs must submit the proposal developed in accordance with Articles 37(2) and 37(3) of the CACM Regulation to the regulatory authorities for approval by no later than 18 months after the entry into force of this Regulation.

(43) According to Article 38 of the CACM Regulation, the price coupling algorithm should produce the results set out in Article 39(2) of the CACM Regulation in a manner which: (i) aims at maximising the economic surplus for single day-ahead coupling for the price-coupled region for the next trading day; (ii) uses the marginal pricing principle according to which all accepted bids will have the same price per bidding zone per market time unit; (iii) facilitates efficient price formation; (iv) respects cross-zonal capacity and allocation constraints; and (v) is repeatable and scalable. Moreover, the price coupling algorithm is to be developed in such a way that it would be possible to apply it to a larger or smaller number of bidding zones.

(44) According to Article 39(1) of the CACM Regulation, in order to produce results, the price coupling algorithm is to use: (i) allocation constraints established in accordance with Article 23(3) of the CACM Regulation; (ii) cross-zonal capacity results validated in accordance with Article 30 of the CACM Regulation; and (iii) orders submitted in accordance with Article 40 of the CACM Regulation.

(45) According to Article 39(2) of the CACM Regulation, the price coupling algorithm should produce at least the following results simultaneously for each market time unit:

(i) a single clearing price for each bidding zone in EUR/MWh; (ii) a single net position for each bidding zone; (iii) the information which enables the execution status of orders to be determined.

(46) According to Article 39(3) of the CACM Regulation, all NEMOs must ensure the accuracy and efficiency of results produced by the single price coupling algorithm.

(47) According to Article 51(1) of the CACM Regulation, from the intraday cross-zonal gate opening time until the intraday cross-zonal gate closure time, the continuous trading matching algorithm is to determine which orders to select for matching such that matching: (i) aims at maximising economic surplus for single intraday coupling per trade for the intraday market timeframe by allocating capacity to orders for which it is feasible to match in accordance with the price and time of submission; (ii) respects the allocation constraints provided in accordance with Article 58(1) of the CACM Regulation; (iii) respects the cross-zonal capacity provided in accordance with Article 58(1) of the CACM Regulation; (iv) respects the requirements for the delivery of results set out in Article 60 of the CACM Regulation; and (v) is repeatable and scalable.

(48) According to Article 51(2) of the CACM Regulation, the continuous trading matching algorithm should produce the results provided for in Article 52 of the CACM Regulation and correspond to the product capabilities and functionalities set out in Article 53 of the CACM Regulation.

(49) According to Article 52(1) of the CACM Regulation, all NEMOs, as part of their MCO function, need to ensure that the continuous trading matching algorithm produces at least the following results: (i) the execution status of orders and prices per trade; and (ii) a single net position for each bidding zone and market time unit within the intraday market.

(50) According to Article 52(2) of the CACM Regulation, all NEMOs must ensure the accuracy and efficiency of results produced by the single continuous trading matching algorithm.

(51) According to Article 62 of the CACM Regulation, as soon as the orders are matched, each NEMO must publish for relevant market participants at least the status of execution of orders and prices per trade produced by the continuous trading matching algorithm in accordance with Article 52(1)(a) of the CACM Regulation and each NEMO must ensure that information on aggregated executed volumes and prices is made publicly available in an easily accessible format for at least 5 years. The information to be published should be proposed by all NEMOs within the proposal for continuous trading matching algorithm pursuant to Article 37(5) of the CACM Regulation.

(52) In terms of general requirements, Article 9(9) of the CACM Regulation requires that all proposals for terms and conditions or methodologies (‘TCMs’) must include a proposed timescale for their implementation and a description of their expected impact on the objectives set out in Article 3 of the CACM Regulation.

6.1.2. EB Regulation

(53) Article 33 of Commission Regulation (EU) 2017/2195 establishing a guideline on electricity balancing (‘the EB Regulation’)[14] defines the requirements for developing a proposal for the establishment of common and harmonised rules and processes for the exchange and procurement of balancing capacity. This proposal is to be developed by two or more TSOs exchanging or mutually willing to exchange balancing capacity and must respect the requirements of Article 32 of the EB Regulation.

(54) According to Article 38(1) of the EB Regulation, two or more TSOs may at their initiative or at the request of their relevant regulatory authorities set up a proposal for the application of one of the three processes for the allocation of cross-zonal capacities: co-optimised process (i.e. co-optimisation), market-based allocation process and allocation process based on an economic efficiency analysis.

(55) Article 40 of the EB Regulation requires TSOs to develop a proposal for the methodology for co-optimisation, in line with requirements specified therein.[15]

(56) Article 40(2) of the EB Regulation states that the co-optimisation methodology is to be based on a comparison of the actual market value of cross-zonal capacity for the exchange of balancing capacity or sharing of reserves and the actual market value of cross-zonal capacity for the exchange of energy.

(57) Article 39 of the EB Regulation sets out the requirements for the calculation of the market value of cross-zonal capacity and provides that the actual market value of cross-zonal capacity in a co-optimised allocation process is to be calculated based on bids in the day-ahead market and based on balancing capacity bids submitted to the capacity procurement optimisation function pursuant to Article 33(3) of the EB Regulation.

6.1.3. ACER and Electricity Regulations

(58) Under Article 6(6) of the ACER Regulation and Articles 8(9) and 9(1) of the Electricity Regulation, ACER is to monitor and analyse the implementation of the CACM Regulation. ACER’s data collection for its monitoring tasks is governed by Article 8(8) of the Electricity Regulation and Article 82(4) of the CACM Regulation.

6.1.4. EEA Agreement

14 OJ L 312, 28.11.2017, p. 6, incorporated into point 52 of Annex IV to the EEA Agreement by Decision of the EEA Joint Committee No. 207/2020 of 11 December 2020.

15 The Authority approved the co-optimisation methodology by Decision No. 006/25/COL. (59) As outlined in section 1, Article 1 of the EEA Agreement defines the aim of the EEA Agreement as achieving a homogeneous EEA based on common rules and equal conditions of competition.

(60) The Decisions of the EEA Joint Committee No. 93/2017, No. 204/2020 and No. 207/2020 set up a mechanism catering for homogeneous interpretation and application of the ACER, CACM, EB and Electricity Regulations throughout the EEA. Under these acts, the Authority is the competent entity to issue binding decisions vis-à-vis the concerned national regulatory authorities of the EFTA States in cases involving one or more EFTA State(s), where ACER is competent on the EU side. The decisions of the Authority are to be based on drafts prepared by ACER. The Authority is to invite the national regulatory authorities of the EFTA States to express their views on the matter, taking full account of the urgency, complexity and potential consequences of the matter.

6.2. Assessment of the legal requirements

(61) The Proposal sets out the Algorithm methodology for Norway.

(62) Considering the objective of the EEA Agreement to achieve a homogeneous EEA based on common rules, as stated above in sections 1 and 6.1.4, the Authority is to adopt decisions consistent with decisions taken by ACER on similar matters.

(63) The essence of the CACM Regulation further calls for a homogeneous approach. The SDAC and SIDC required by the CACM Regulation rely on common algorithms. The algorithm for SDAC is the Price Coupling of Regions solution (‘PCR’), developed by NEMOs, at first under early implementation initiatives and pilot projects and then within the framework of the CACM Regulation. The algorithm for SIDC is incorporated in the Cross Border Intraday (‘XBID’) solution, developed in cooperation between NEMOs and TSOs within the framework of the CACM Regulation. Relevant market participants in Norway have joined both the PCR and the XBID projects since their launch. The Norwegian bidding zones participate in SDAC and SIDC and thus in practice apply the algorithms for SDAC and SIDC. As a consequence, any divergent requirement for the Algorithm methodology for Norway would alter the participation of Norwegian market participants to the SDAC and SIDC, as well as the common algorithms and thus the proper functioning of the internal electricity market.

(64) The Authority, in cooperation with ACER, assessed the compliance of the Proposal with the requirements incorporated into the EEA Agreement under the ACER, CACM, EB and Electricity Regulations and here above recalled. It raises the following considerations in support of its amendments to the Proposal.

(65) The Authority, bearing in mind the need to ensure homogeneity across the EEA, considers that the Proposal, to the extent it is aligned on the Algorithm methodology set for the EU by ACER Decisions No. 08/2018 and 04/2020 (‘the initial Algorithm methodology for the EU’), complies with the above requirements.

(66) The Authority made changes in the ‘Whereas’ section, Articles 2, 3 and 19 of the Proposal, points (5.7) of Annex 1 to the Proposal and points (4.4) and (6.13) of Annex 2 to the Proposal to reflect the application of this Decision for Norway, the applicable legal framework and the adaptations foreseen for the incorporation of the relevant legal framework into the EEA Agreement. The Authority also added a new Article, Article 22, to reflect the procedure set out in point 47 of Annex IV to the EEA Agreement for the determination of the Algorithm methodology for Norway.[16] The Authority finally amended Articles 4(17) and 5(15) of the Proposal to align the timing for the delivery of the amended functionalities for the calculation of scheduled exchanges in case of amendment to the methodologies for calculating scheduled exchanges for the day-ahead and intraday timeframes for Norway on the timing for such amendments for the EU.

(67) The Authority furthermore made several changes, described below, in order to align parts of the Proposal on ACER Decision No. 11/2024 for the EU.

6.2.1. Requirements for the development and for the content of the Proposal

(68) The Norwegian NEMOs developed the Proposal and consulted on it in accordance with Article 12 of the CACM Regulation, as detailed in section 2 of this Decision. The Norwegian NEMOs submitted the Proposal to NVE-RME on 19 November 2021 and 24 November 2023.

(69) The Proposal provides a time plan as well as a description of the impacts on the objectives of the CACM Regulation.

(70) The Proposal therefore complies with the requirements for the development and for the content of the Proposal specified in Articles 9(9) and 12 of the CACM Regulation.

6.2.2. Requirements related to the R&D work

(71) Aligning on the approach undertaken by ACER for the EU, the Authority considers that any changes to the Algorithm methodology to include co-optimisation in the SDAC algorithm must be based on a thorough examination of different approaches, to fully understand their technical feasibility, impacts and implications. This requires research and development (‘R&D’) work, together with TSOs.

(72) The Authority notes that limited R&D work has been carried out to date, and that one of the key elements of the Proposal is an R&D plan in its Article 4(16), which consists of three milestones, names the areas to be investigated and includes minimum requirements for stakeholder engagement during the R&D phase. The proposed milestones are as follows: (i) completion of the Bidding Guide[17] process by 1 January 2025; (ii) provision of an updated common set of requirements by 1 January 2026 and (possible) amendment of the SDAC products; and (iii) further R&D to be carried out only if the intention to apply co-optimisation is expressed by TSOs or if requested by the regulatory authorities pursuant to Article 38(1) of the EB Regulation. The proposed areas to be investigated include – but are not limited to – the Bidding Guide and Bidding Structure[18] outcomes, options on unilateral and multilateral linking of standard balancing capacity products (‘SBCPs’) and day-ahead products and order types, market-time units (‘MTU’) resolution and TSOs requirements for deterministic compatibility of flow-based approach.

(73) Aligning on ACER Decision No. 11/2024 for the EU and bearing in mind the considerations and documents[19] ACER took into account in its decision, the Authority

16 For the avoidance of doubt, deadlines set out in the Proposal, as amended by the Authority, that precede the date of implementation of the Algorithm methodology annexed to the present Decision are to be understood as references to the date of implementation of this methodology.

17 Defined in Article 2 of the Proposal. See below recital (82) with regard to this definition. 18 Defined in Article 2 of the Proposal. See below recital (82) with regard to this definition. 19 Roadmap study, performed by the day-ahead algorithm service provider with input from NEMOs and TSOs (Co-optimization Roadmap Study) and the Welfare Study commissioned by ACER (Welfare Benefits of Co-Optimising Energy and Reserves).

has revised the proposed R&D plan, focusing on the following aspects: scope, timeline, stakeholder engagement and next steps.

6.2.2.1. R&D scope

(74) The Authority defined a non-exhaustive list of R&D areas in Article 4(15) of Annex I. Beyond those areas which were at least partially identified in the Proposal,[20] the revised scope of the R&D also covers:

(a) different product designs, which are particularly important for this area. The Authority expects that the R&D explores at least such a product design where market participants are not required to forecast the day-ahead energy market outcome when bidding for balancing capacity;

(b) bid design which properly reflects at least variable and fixed costs;

(c) compatibility of co-optimisation with Commission Regulation (EU) 2017/1485 of 2 August 2017 establishing a guideline on electricity transmission system operation (‘SO Regulation’);[21]

(d) potential amendments to back-up and fallback procedures for both day-ahead energy and balancing capacity. R&D should identify which procedures (back-up, fallback and curtailment) need to be amended and how, whereas the actual amendment of these procedures is beyond the scope of the R&D phase;

(e) bid information exchanges and governance of operation activities between NEMOs and TSOs, including data governance.

6.2.2.2. R&D timeline and stakeholder engagement

(75) The Authority is of the view that the necessary R&D must be carried out as soon as possible, and not depend on a notification from TSOs or a request by the regulatory authorities, as stated in the Proposal. Furthermore, as the objective of the R&D phase is to inform amendments to the Algorithm methodology and the related TCMs, R&D must be carried out before any amendments are proposed and not run in parallel or commence after the update of the common set of SDAC requirements or (potential) amendment of the terms and conditions for SDAC products. Additionally, the R&D phase must be also appropriately structured and must ensure sufficient involvement of market participants and ACER at key stages of the process.

(76) Considering the above, the Authority has revised and detailed the R&D plan set out in Article 4(16) of the Proposal. The final, approved R&D plan consists of four R&D phases, each ending with a report to be submitted to ACER by a given deadline. Involvement of market participants is encouraged in all phases of the R&D, but explicitly required when investigating bidding products and bidding formats, as these two areas are particularly relevant for them.

(77) The four reports and deadlines are specified in Article 4(16) of Annex I and explained below:

(a) by March 2025, submission of a first draft report (R0) covering R&D on bidding products, bidding formats and prices. The Authority acknowledges that NEMOs and TSOs proposed a later deadline in their discussions with ACER for

20 E.g. points (a), (c), (e), (f) and (g) of Article 4(15) of the Proposal.

21 OJ L 220, 25.8.2017, p. 1, as incorporated into point 51 of Annex IV to the EEA Agreement by Decision of the EEA Joint Committee No. 206/2020 of 11 December 2020.

its Decision No. 11/2024 for the EU. Aligning on this decision, the Authority notes that the deadline of March 2025 is time efficient if the review of the consultants’ report is done by ACER, NEMOs and TSOs simultaneously. In addition, it creates an environment where all parties are equally informed, which encourages constructive exchanges on the draft report at an early stage, either in established platforms (e.g. Joint Expert Team on the Algorithm) or in specific ad-hoc meetings, if necessary. The parallel review also allows to consult market participants on the report earlier, already in May 2025. For transparency, the documents published for consultation should include the draft report (R0) and the assessment of the draft report done by NEMOs, in cooperation with TSOs, as well as ACER’s assessment of the draft report.

(b) by 30 September 2025, submission of a new version (R1) of the R0 report, updated based on the public consultation’s results. The views of market participants must be carefully considered in finalising R1, because this updated report must select options for product design and bid design to be further assessed in the next R&D phases. The deadline of 30 September 2025, based on NEMOs’ and TSOs’ comments in the framework of ACER Decision No. 11/2024 for the EU, ensures that NEMOs and TSOs have enough time to consult market participants (minimum a month), evaluate their feedback and update the report accordingly. Before the start of the next R&D phase, ACER should be given the possibility to review the list of selected options and complement it with additional options to be also assessed in the next R&D phases.

(c) by 31 May 2026, submission of the second report (R2) covering areas listed in points (d) to (g) of Article 4(15) of Annex I. R2 must conclude on the technical feasibility of the options selected in R1. Aligning on ACER Decision No. 11/2024 for the EU, the Authority notes that the deadline of 30 May 2026 is based on NEMOs’ and TSOs’ estimates for the duration of this phase.

(d) by 30 November 2026, submission of the third report (R3), covering the remaining areas, i.e. points (h) to (i) of Article 4(15) of Annex I. This third R&D phase lasts six months. The Authority acknowledges that NEMOs and TSOs proposed a later deadline in their discussions with ACER for its Decision No. 11/2024 for the EU. Aligning on this decision, the Authority considers that it will be more efficient to develop proposals for amendments and consult them with market participants once also this last phase of R&D work is completed. With no public consultations, a shorter duration of this phase is justified.

6.2.2.3. Next steps following the completion of the R&D work

(78) The Authority expects that the outcomes of the R&D work will provide sufficient information to determine the most appropriate approach to implement co-optimisation in the SDAC algorithm and to estimate the timeline for this implementation.

6.2.3. Requirements related to co-optimisation in the Algorithm methodology

(79) The Proposal acknowledges that further R&D on co-optimisation is needed before a fully-fledged methodology can be described and implemented (recital (45) of the Proposal). At the same time, the Proposal already specified certain high-level requirements related to co-optimisation in relevant provisions of the Algorithm methodology:

(a) in the main document, co-optimisation-related references were included in Articles 1(1), 3(4), 3(5)(c), 4(2), 4(5), 4(11), 4(12), 4(13), 4(18), 12(5), 12(6) and 12(13).

(b) in Annex 1 to the Algorithm methodology, co-optimisation-related requirements were added to the common set of requirements for the price coupling algorithm in section 7.

(c) in Annex 3 to the Algorithm methodology, co-optimisation-related provisions were added to the Algorithm monitoring methodology for single day-ahead coupling in Articles 1(4), 10(2), 10(3), 11(f), 13 and 14.

(80) Aligning on ACER Decision No. 11/2024 for the EU and acknowledging ACER’s discussions with NEMOs and TSOs on the tentative implementation deadline, the Authority considers that it is premature to insert the requirements mentioned in recital (79) in the Algorithm methodology, as they are not yet applicable, and their further specification and implementation is anyway subject to future R&D outcomes. Therefore, to prevent confusion with the existing and applicable provisions of the Algorithm methodology, the Authority has deleted them from the main document and Annex 3 to the Algorithm methodology. The Authority has kept co-optimisation-related requirements only in Annex 1 to the Algorithm methodology, as they are clearly denoted as ‘COOPT’ to differentiate them from ‘EXISTING’ requirements. For the avoidance of doubt, the Authority has clarified in Annex 1 and recital (41) of the ‘Whereas’ section of the Algorithm methodology that the ‘COOPT’ requirements are not yet applicable, and that their specification and implementation is subject to further R&D.

6.2.4. New definitions

(81) The Proposal added new definitions in its Article 2: ‘bidding guide’, ‘bidding structure’, ‘linking’ and ‘SBCPs’.

(82) The Authority does not see the need for defining ‘bidding guide’, ‘bidding structure’ and ‘linking’ at this stage, since these definitions might need to be amended based on the outcome of the R&D work. A more general wording for intertemporal and cross-product dependencies seems more appropriate at this point in time. Hence, the Authority has deleted these definitions.

(83) For consistency with the EB Regulation, the Authority aligned the definition of ‘SBCPs’ with the terminology used in Article 25(2) of the EB Regulation and the related methodology, namely ‘Standard Products for Balancing Capacity’ or ‘SPBC’.

(84) Finally, the Authority has defined two new terms which apply to the ‘COOPT’ requirements specified in Annex 1:

(a) ‘TSO balancing capacity (‘BC’) demand’

The definition of TSO BC demand refers to Article 32(1) of the EB Regulation and therefore implicitly includes the consideration of sharing of reserves and requirements from the SO Regulation. Furthermore, TSO BC demand is defined per bidding zone or scheduling area to specifically allow the price coupling algorithm to consider the requirement of Article 157(2)(g) of the SO Regulation.

(b) ‘SPBC supply order’

While the EB Regulation mainly refers to balancing services providers bids for balancing capacity or SPBC bids, the Algorithm methodology uses the term ‘order’ which is defined in Article 2(21) of the CACM Regulation.[22] While the terms ‘balancing capacity bids’ and ‘SPBC supply orders’ have essentially the same meaning, the definition of ‘SPBC supply order’ for the Algorithm methodology is in line with the terminology used in the CACM Regulation.

Additionally, in the Authority’s understanding, a SPBC supply order is the same as what is addressed (but not explicitly defined) as a balancing capacity bid under the EB Regulation.

6.2.5. Requirements linked to the methodology to calculate intraday auctions (‘IDAs’)’ scheduled exchanges

(85) The Proposal, in its Article 6(2), states that the IDA algorithm is to calculate scheduled exchanges between bidding zones and between scheduling areas as well as scheduled exchanges between NEMO trading hubs in accordance with the methodology for calculating scheduled exchanges for the day-ahead timeframe, applied for the needs of IDAs mutatis mutandis ‘(to the exception of the deadlines set forth in Article 7 paragraph 3 of such methodology, which are not applicable to IDAs).’

(86) The Authority understands that the proposed text is to ensure that the deadlines specified in Article 7(3) of the methodology for the day-ahead scheduled exchanges do not apply to IDAs.

(87) The Authority notes that the application of the methodology for the day-ahead scheduled exchanges to IDAs is meant to be only an interim solution. While the algorithm used for IDAs is essentially the same as the one used for SDAC, IDAs formally remain part of SIDC (and not SDAC), and the IDAs scheduled exchanges fall under the scope of the methodology for calculating the scheduled exchanges for the intraday timeframe (and not the day-ahead one). Therefore, the intraday scheduled exchanges methodology must be amended to include the rules applicable for IDAs.

(88) Given the above, the Authority has specified in Article 6(2) of Annex I that the day-ahead scheduled exchanges methodology applies to IDA (mutatis mutandis) only until the methodology for calculating scheduled exchanges for the intraday timeframe is amended to include the specific rules for the calculation of the scheduled exchanges for IDAs. The Authority has made related changes to Article 6(13) and Article 6(16) of the main document as well as to point (10.3) of Annex 2 to the Algorithm methodology to ensure consistency throughout the Algorithm methodology.

(89) The Authority has also deleted the proposed exception. The Authority does not see the need to explicitly state that the deadlines in Article 7(3) do not apply to IDAs, since the methodology for day-ahead scheduled exchanges anyway is to be applied mutatis mutandis, i.e. with the necessary changes made considering the differences between the two calculations.

6.2.6. Annex 1 of the Proposal: Common set of requirements for the price coupling algorithm

(90) Annex 1 of the Proposal includes sections 1 to 6 listing the existing (i.e. already applicable) requirements related to day-ahead energy and a new section 7 outlining the proposed requirements related to co-optimisation. The Authority has substantially revised the structure of Annex 1 by integrating most of the proposed requirements from section 7 into sections 1 to 6, however, clearly denoting them as ‘COOPT’ to

22 Article 2(21) of the CACM Regulation defines ‘order’ as an intention to purchase or sell energy or capacity expressed by a market participant subject to specified execution conditions.

differentiate them from the ‘EXISTING’ requirements. In section 7, the Authority has kept only those requirements which cannot be assigned to any of the preceding sections (i.e. requirements related to cross-product linking). This improves clarity by avoiding duplication of requirements or unnecessary cross-references and establishes consistency with the functioning of the SDAC algorithm, in preparation for the implementation of co-optimisation. At the same time, different denotations (‘COOPT’ versus ‘EXISTING’) ensure that there is no ambiguity and confusion between the already applicable requirements and those not yet applicable, as their further specification and implementation is subject to R&D.

(91) The Authority has also revised the wording of certain requirements to improve clarity and ensure consistency with the definitions used in the main document.

(92) In the column ‘requirement deadlines’, the Authority has denoted all co-optimisation-related requirements as ‘COOPT’ and clarified that they are not yet applicable and subject to further R&D (see recital (41) of the ‘Whereas’ section of Annex I as well as footnote 3 in Annex II to this Decision).

(93) The Authority notes, from ACER Decision No. 11/2024 for the EU, that requirements have been introduced on the basis of the harmonised cross-zonal capacity allocation methodology (‘HCZCAM’) in accordance with Article 38(3) of the EB Regulation, as approved for the EU by ACER by Decision No. 11/2023. The HCZCAM is still to be determined for Norway in accordance with the relevant requirements set out in point 47(d) of Annex IV to the EEA Agreement. Bearing in mind the need to ensure homogeneity across the EEA, the Authority supports the proposed requirements for the purposes of the Algorithm methodology. The Authority merely amended points (1.1.c), (2.1.l) and (2.1.n) of Annex 1 to the Proposal to reflect the status of adoption of the HCZAM under the EB Regulation. The Authority’s approach is without prejudice to the determination of the HCZCAM for Norway.

(94) The added requirements are the following:

Requirement Annex 1 point(s) Economic surplus maximisation 1.1.c Result of economic surplus from the exchange of balancing 5.6.c capacity or sharing of reserves

Multiple balancing capacity uses of the same cross-zonal 2.1.m capacity 2.1.n 5.2.l Reserve requirements of the SO Regulation 3.4

3.5

Possibility to limit the maximum volume of cross-zonal capacity 2.1.l for the exchange of balancing capacity or sharing of reserves Consideration of balancing capacity inputs for the co-optimised 1.1.a.iii allocation process 1.1.a.iv

(95) Some requirements in Annex 1 of the Proposal refer to requirements or concepts related to day-ahead energy to be considered for balancing capacity (e.g. point (7.3.a) or point (7.4.d)). The Authority has revised these requirements to better capture the differences between day-ahead energy and balancing capacity:

(a) The term ‘net position’ is defined in Article 2(5) of the CACM Regulation and relates to the commercially scheduled electricity imports and exports. As balancing capacity exchange does not necessarily relate to electricity flows across borders but only to the reservation of cross-zonal capacity for a potential exchange of balancing energy, this term cannot be used for balancing capacity.

Aligning on ACER Decision No. 11/2024 for the EU and acknowledging ACER’s agreement with TSOs in this context, the Authority considers that no equivalent term for balancing capacity is needed as the results defined under points (5.2.h) to (5.2.k) of Annex 1 of the revised Proposal (i.e. Annex II to this Decision) are sufficient.

(b) The Authority has added a new requirement in point (3.6) of Annex 1 of the revised Proposal to consider the relevant allocation constraints from the day-ahead timeframe. The Authority considers the allocation constraint for losses (i.e. point (3.1.d) of Annex 1 to the Proposal) as not applicable for balancing capacity due to uncertain energy flows in case of balancing capacity.

(c) Scheduled exchanges relate to (energy) net positions and as such, this concept does not apply to balancing capacity. Possible balancing energy flows from balancing capacity need to be considered for requirements in points (2.1.h.ii) and (3.6) of Annex 1 to the revised Proposal. The wording of the requirement in point (2.1.h.ii) has been adjusted accordingly.

(d) Aligning on ACER Decision No. 11/2024 for the EU and acknowledging ACER’s agreement with TSOs in this context, the Authority considers that the price coupling algorithm would not need to perform an available transfer capacity (‘ATC’) extraction from the allocated flow-based cross-zonal capacities for the needs of balancing energy platforms. If necessary (see recital (101)(b)), this should be addressed within the relevant capacity calculation processes.

(96) The Authority has revised the requirements concerning cross-product linking by replacing requirements in points (7.5.a), (7.5.b) and (7.5.c) of the Proposal with a more general requirement for linking (see point (7.1) of Annex 1 to the revised Proposal). The Authority notes that the formulation is general and should be further specified based on the R&D work. The Authority has moved all the requirements related to cross-product linking to section 7 (i.e. points (7.4.h), (7.4.m), (7.4.n)). Finally, the Authority, aligning on ACER Decision No. 11/2024 for the EU and acknowledging the TSOs’ request in the context of this decision, has added a new requirement in point (7.2) in Annex 1 to the revised Proposal to define the prioritisation rule for links between day-ahead energy and SPBC in case of equal social welfare results.

(97) Still aligning on ACER Decision No. 11/2024 for the EU, the Authority made the following additional changes.

(98) Acknowledging ACER’s agreement with TSOs in this context, the Authority has added a new requirement in point (1.1.b) of Annex 1 to the revised Proposal to specify, as part of the TSO BC demand, the consideration of sharing of reserves between load frequency control blocks or the equivalent process within a load frequency control block.

(99) Bearing in mind the TSO proposal ACER took into account for its decision, as well as considering the expected decommissioning of the TERRE platform,[23] the Authority has deleted all references to the replacement reserves process and limited the support of SPBC to automatic frequency restoration reserves and manual frequency restoration reserves in the requirement specified in point (1.1.a.iii) of Annex 1 to the revised Proposal.

23 Trans European Replacement Reserves Exchange, TERRE Stakeholder Workshop, 17 May 2024.

(100) The Authority considers that a requirement for identifying the locational source of the procured SPBC to consider the requirement of Article 18(2)(b) of the SO Regulation, according to which the alert state of the transmission system is triggered, among other factors, based on the availability of TSOs’ reserve capacity, should be addressed within the R&D focus area foreseen under Article 4(15)(d) of Annex I.

(101) The Authority has also deleted some requirements for co-optimisation to avoid repetition or for the following reasons (if not due to the reasons already mentioned above):

(a) The Authority has deleted point (7.4.i) from Annex 1 to the Proposal, considering the TSOs’ input ACER took into consideration whereby, considering the price-taking TSO BC demand and the prioritisation of cross-zonal capacity for day-ahead energy,[24] an exchange of balancing capacity cannot cause an unsatisfied TSO BC demand. A prioritisation of SPBC supply orders in case of cross-product linking for satisfying the TSO demand would be against the requirement specified in point (7.2) of Annex 1 to the revised Proposal. The consideration of linked products in case of unsatisfied TSO BC demand may be investigated as part of R&D on curtailment procedures.

(b) The Authority has deleted point (7.3.o), the last sentence of point (7.3.m) and point (7.4.k) from Annex 1 to the Proposal. The Authority understands that the deleted provisions imply a different approach, for flow-based and coordinated net transfer capacity, on specific bidding zone borders for the allocation of cross-zonal-capacity in SDAC and for balancing energy. The balancing energy platforms currently operate with the cross-zonal capacity values in the form of ATC either as remainders of net transfer capacity values (in regions operating under a coordinated net transfer capacity approach) or as the ATCs extracted from the flow-based domain (in flow-based regions). Although the Authority understands that the extracted ATC values for the balancing energy platforms are always within the limits of the original flow-based cross-zonal capacities, a consistent application of the flow-based approach over the different timeframes would allow for a more efficient use of cross-zonal capacity. In any case, the Authority expects that, by the time co-optimisation can be implemented, the balancing energy platforms will be able to apply the flow-based approach.

(c) The Authority has deleted point (7.4.l) from Annex 1 to the Proposal since TSOs are the ones who are required to publish the information pursuant to Article 12(3)(f) of the EB Regulation, and not the price coupling algorithm as such.

(102) While not specifically related to co-optimisation, the Authority has also made minor revisions to Annex 1 to the Proposal regarding the requirements related to day-ahead energy. These are mostly editorial changes and do not impact the current application of these requirements:

(a) The Authority has revised points (1.1.a.ii) and (1.1.b), aligning on ACER Decision No. 11/2024 for the EU which implemented revisions proposed by NEMOs.

(b) The Authority has deleted point (1.n) as all elements of this requirement are already addressed under section 5.

(c) The Authority has revised points (1.2.a), (1.2.h), (1.3.f), (2.1.h), (3.1.d), (3.2), (3.3), (5.1.a), (5.1.b), (5.1.c), (5.2.a), (5.6.a), (5.6.b), (5.2.a), (5.2.h), (5.4.a), (5.8) to either make them generally applicable also for balancing capacity products

24 Requirement 1.1.i of Annex 1 to the revised Proposal.

once co-optimisation is implemented, or to limit their scope to day-ahead energy.

To ensure consistency with point (3.3), the Authority has made the same revisions to the equivalent requirements in Annex 2.

(d) The Authority has also broadened the scope of the requirement in point (5.2.h), so that it applies to both coordinated net transfer capacity and flow-based approaches (as outlined in point (5.3) of Annex 1 to the revised Proposal), aligning on existing practice.

(e) The Authority has corrected the references in points (5.8) and (5.9) so that they refer to the right methodology.

(103) With regard to the granularity of the output of the price coupling algorithm as per points (5.2.h), (5.2.i), (5.2.j), (5.2.l) of Annex 1 to the revised Proposal, the Authority notes that the TSO BC demand is defined in the Algorithm methodology per bidding zone or scheduling area. In line with this definition, the relevant outputs must be provided with the same granularity.

6.2.7. Annex 2 and Annex 3

(104) The Authority accepted the Proposal’s point (6.2.c) of Annex 2 related to the expected go-live of IDAs. Additionally, as already mentioned in recital (88), the Authority has amended point (10.3) of Annex 2 to ensure consistency in the reference of the specific rules for the calculation of the scheduled exchanges for IDAs.

(105) As explained in recital (80), the Authority has deleted the proposed indicators related to co-optimisation in Annex 3 (algorithm monitoring methodology for single day-ahead coupling).

(106) Any additional revisions by the Authority in Annex 2 and Annex 3 are editorial and hence not discussed here.

6.2.8. The list of entities to which the Algorithm methodology applies

(107) Article 1(4) of the Proposal states that the Algorithm methodology is to apply to NEMOs and TSOs listed in Appendix 1. The Authority notes that, formally, NEMOs are the only entities responsible for the development of the Algorithm methodology.

The Authority’s decision furthermore only applies for Norway. The Authority has therefore deleted Appendix 1 and specified that the Algorithm methodology only applies for Norway in the ‘Whereas’ section.

(108) Notwithstanding the above, the Authority recognises the importance of cooperation between NEMOs and TSOs in integrating co-optimisation in the SDAC algorithm. The need to involve TSOs is reflected in many provisions of the Algorithm methodology, where all NEMOs are required to carry out their tasks ‘in cooperation with all TSOs’.

6.2.9. Other requirements in the main document not linked to co-optimisation

(109) Aligning on ACER Decision No. 11/2024 for the EU and the considerations ACER took into account for its decision, the Authority included minor amendments to Articles 4(1) and 6(1) of Annex I regarding the output of the price coupling algorithm for day-ahead energy and the output of the intraday auction algorithm. The Authority understands that the Algorithm methodology should list the minimum required outputs of each relevant algorithm and that additional outputs may be provided. 7 CONCLUSION

(110) For the above reasons, the Authority considers that the amendments detailed in section 6 are necessary to ensure that the Proposal is in line with the requirements and the objectives of the CACM, EB and Electricity Regulations, as well as to improve the editorial quality.

(111) Therefore, the Authority approves the Proposal subject to the necessary substantive and editorial amendments. Annexes I, II, III, IV and V to this Decision determine for Norway the Algorithm methodology, as amended and approved by the Authority.

HAS ADOPTED THIS DECISION:

1. This Decision applies to Norway.

2. The determination of the Algorithm methodology for Norway, pursuant to Articles 37(1) and 37(5) of the CACM Regulation, is approved as set out in Annexes I, II, III, IV and V to this Decision. These annexes form an integral part of this Decision.

3. This Decision is addressed to NVE-RME.

4. This Decision enters into force upon notification to NVE-RME.

5. This Decision is authentic in the English language.

Done at Brussels,

For the EFTA Surveillance Authority

Arne Røksund Stefan Barriga Árni Páll Árnason President College Member Responsible College Member

Melpo-Menie Joséphidès Countersigning as Director, Legal and Executive Affairs

This document has been electronically authenticated by Arne Roeksund, Melpo-Menie Josephides.
