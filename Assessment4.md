# Literature Review: AI and IoT in Smart Transportation Systems
 
**Unit:** MIT653 Research Methods | **Group:** 3 | **Trimester:** 3, 2026  
 
**Research question:** How is artificial intelligence applied in IoT-based smart transportation systems, and what are the main benefits and limitations?
 
## Task 1: Keywords for the Literature Search
 
AI, artificial intelligence, machine learning, deep learning, IoT, Internet of Things, AIoT, smart transportation, intelligent transportation systems, traffic prediction, traffic control, route planning, transportation safety, connected vehicles.
 
Example search string:
 
`("artificial intelligence" OR "machine learning" OR "deep learning") AND ("Internet of Things" OR IoT OR AIoT) AND ("smart transportation" OR "intelligent transportation system" OR traffic)`
 
## Task 2: Literature Sources, Databases and Inclusion Criteria
 
- **Literature types:** peer-reviewed journal reviews and original research, plus one preprint.
- **Search sources:** Google Scholar, publisher websites and arXiv.
 
| Include | Exclude |
|---|---|
| Published 2022–2026 | Published before 2022 |
| Written in English | Other languages |
| Addresses AI/ML in transport, with IoT or connected data | Unrelated to transport |
| Journal article, or a clearly labelled preprint | Blogs, advertisements and opinion pages |
| Informs applications, benefits or limitations | Duplicate records |
 
## Task 3: Analysis of Ten Articles
 
### 3.1 Common themes across the papers
 
- **Traffic prediction and management** is the most prominent application, covering forecasting, congestion and signal control (P2, P7, P8, P10).
- **Safety** includes accident and road-anomaly detection and driver monitoring (P1–P5).
- **Mobility services** include routing, parking and lighting (P1, P4, P6).
- **IoT connectivity** supplies the data and communication on which many applications rely (P1, P3, P4, P6, P9, P10).
- **Barriers** include security, privacy, data quality, integration and scalability.
 
### 3.2 Key findings and methodologies used
 
Most selected studies are reviews or surveys (P1, P2, P4, P6–P9). Saxena (2024) is an overview preprint. Only two present their own system: a vehicle-safety prototype (Jagatheesaperumal et al., 2024) and a simulated adaptive traffic system (Lilhore et al., 2022).
 
The reported benefits are smoother traffic, shorter waiting and travel times, improved safety and lower environmental impact. These should be read with caution: review findings depend on the studies they summarise, while prototype and simulation results do not establish city-wide effectiveness.
 
### 3.3 Research gaps and unresolved issues
 
| Gap | Issue | Possible research question |
|---|---|---|
| Real-world validation | Little direct evidence of long-term, large-scale performance in this sample | How do AIoT systems perform in operating road networks over time? |
| Security and privacy | Vehicle and location data need protection | How can data be shared usefully while protecting privacy? |
| Data quality and availability | Public datasets are limited and multimodal data is hard to combine | How can predictions stay reliable with incomplete sensor data? |
| Real-time performance | Latency and computing demands are often under-assessed | Which models balance accuracy and response time? |
| Interoperability and legacy systems | Devices and platforms may not work together | How can AI be integrated with existing infrastructure? |
| Cost and scalability | Infrastructure costs may limit adoption | How can solutions scale affordably, including in smaller cities? |
 
### 3.4 How each paper contributes to the research topic
 
| Paper | Contribution to the research topic and question |
|---|---|
| P1. Mukhopadhyay et al. (2024) | Links ML methods to IoT applications. |
| P2. Azad et al. (2024) | Classifies applications and shows research challenges. |
| P3. Jagatheesaperumal et al. (2024) | Gives a concrete vehicle-safety application. |
| P4. Oladimeji et al. (2023) | Provides the broad technology foundation. |
| P5. Saxena (2024) | Explains benefits and legacy-system limits. |
| P6. Anthony Jnr (2024) | Explains how AI and IoT fit together in smart cities. |
| P7. Almukhalfi et al. (2024) | Supports comparison of traffic-management approaches. |
| P8. Sayed et al. (2023) | Gives the technical basis of forecasting. |
| P9. Elassy et al. (2024) | Connects ITS to sustainability and security. |
| P10. Lilhore et al. (2022) | Gives evidence for an integrated ML and IoT design. |
 
### 3.5 Summary of key insights from each paper
 
#### P1. Mukhopadhyay et al. (2024)
 
- **Focus and method:** Review of IoT-enabled transport using ML
- **Themes:** IoT and ML foundations; traffic management and connected vehicles; safety, parking and smart-city services
- **Key insights:** IoT and ML support navigation, traffic control, parking, lighting and collision identification. Security, scalability, interoperability and cost are challenges.
- **Limitations:** Not described as a systematic, repeatable review; no controlled test of one system
 
#### P2. Azad et al. (2024)
 
- **Focus and method:** Review of 11 ITS applications and 48 proposals
- **Themes:** Traffic prediction and operations; road safety and perception; comfort, autonomous driving and open challenges
- **Key insights:** ML supports traffic, safety, comfort and self-driving applications. Public datasets, multimodal data, latency and robustness remain issues.
- **Limitations:** Synthesises selected studies; results from limited or simulated settings may not transfer
 
#### P3. Jagatheesaperumal et al. (2024)
 
- **Focus and method:** Original research: proposed AIoT safety framework and prototype
- **Themes:** AIoT vehicle-safety design; driver and surrounding-vehicle monitoring; vehicle connectivity and alerting
- **Key insights:** Combines drowsiness and alcohol detection, speed indication, alerts and Li-Fi communication. Real-world reliability needs further evaluation.
- **Limitations:** Prototype only; drowsiness detection needs real-world testing, including drivers wearing glasses
 
#### P4. Oladimeji et al. (2023)
 
- **Focus and method:** Literature review; 123 articles screened, 103 reviewed
- **Themes:** AI applications; mobility benefits; security, privacy and interoperability
- **Key insights:** IoT, ML and big data support routing, parking, lighting and accident detection. Privacy, security and interoperability are barriers.
- **Limitations:** Barriers include scalability, data quality and cost
 
#### P5. Saxena (2024)
 
- **Focus and method:** Preprint overview comparing traditional and AI-driven traffic management
- **Themes:** AI traffic management; incident response and driver assistance; data and integration
- **Key insights:** AI can improve flow, incident handling and safety, but needs good real-time data and integration with existing infrastructure.
- **Limitations:** Preprint; needs high-quality real-time data and integration with legacy infrastructure
 
#### P6. Anthony Jnr (2024)
 
- **Focus and method:** Survey of AIoT and distributed technologies
- **Themes:** AIoT; distributed technologies; intelligent mobility services
- **Key insights:** AI, IoT and distributed technologies can enable intelligent mobility services and data sharing.
- **Limitations:** Study-specific limitations to be confirmed from the full text
 
#### P7. Almukhalfi et al. (2024)
 
- **Focus and method:** Survey of ML and deep learning in traffic management
- **Themes:** Machine learning; deep learning; traffic management
- **Key insights:** These methods have benefits and drawbacks that matter for practical traffic management.
- **Limitations:** Usefulness depends on data, model performance and deployment conditions
 
#### P8. Sayed et al. (2023)
 
- **Focus and method:** Review of ML and deep learning for traffic-flow prediction
- **Themes:** Traffic-flow prediction; machine learning; deep learning
- **Key insights:** AI models learn traffic patterns to forecast flow, although obstacles to application remain.
- **Limitations:** Obstacles remain in applying these methods to traffic prediction
 
#### P9. Elassy et al. (2024)
 
- **Focus and method:** Review of ITS components with case studies
- **Themes:** ITS components; sustainability; security and privacy
- **Key insights:** Vehicular networks, intelligent traffic lights and mobility prediction can improve efficiency, safety and sustainability. Security and privacy are concerns.
- **Limitations:** Security and privacy challenges in deployment
 
#### P10. Lilhore et al. (2022)
 
- **Focus and method:** Original research: ML and IoT adaptive traffic system, evaluated by simulation
- **Themes:** Adaptive signal control; IoT sensing; anomaly detection
- **Key insights:** Adaptive signals and DBSCAN anomaly detection outperformed conventional traffic management in the authors’ experiments.
- **Limitations:** Evaluated by simulation, so real-road performance is not established
 
## Task 4: Outline of the Literature Review
 
1. Introduction
2. Purpose and Aims
3. Literature Review Process
4. Concept Matrix
5. Literature Map (themes: traffic management, safety, mobility services, IoT connectivity, benefits, limitations)
6. References
 
## Task 5: Literature Review Report
 
### 5.1 Introduction
 
Growing urban traffic creates congestion, delay, safety risks and pollution. Smart transportation systems respond by combining Internet of Things (IoT) technologies, which sense and transmit transport data, with artificial intelligence (AI) and machine learning (ML), which turn that data into predictions and decisions. Reported applications include traffic prediction, signal control, parking, route planning and vehicle safety (Oladimeji et al., 2023; Azad et al., 2024). Their practical value also depends on data quality, security, interoperability and performance outside controlled settings. This review examines ten studies on these applications, benefits and limitations.
 
### 5.2 Purpose and Aims of the Literature Review
 
The purpose is to summarise and compare current knowledge about AI in IoT-based smart transportation and to identify areas needing further research. The aims are to:
 
1. identify the main AI applications and methods;
2. compare the reported benefits;
3. examine technical and implementation limitations; and
4. identify research gaps and unresolved issues.
 
### 5.3 Literature Review Process
 
We searched Google Scholar, publisher websites and arXiv using the keywords in Task 1 and applied the criteria in Task 2. Group members each proposed papers, duplicates were removed, and further relevant papers were added to reach ten. This is a focused review, not a systematic review.
 
### 5.4 Concept Matrix
 
 
<img width="1256" height="645" alt="image" src="https://github.com/user-attachments/assets/3d0dd7dd-cf12-4d59-9ba6-1928954ed9cf" />

 
### 5.5 Literature Map
 
<img width="1078" height="834" alt="image" src="https://github.com/user-attachments/assets/936e9c24-7ad9-4874-996b-87103b535afe" />

 

 
### 5.6 References
 
Almukhalfi, H., Noor, A., & Noor, T. H. (2024). Traffic management approaches using machine learning and deep learning techniques: A survey. *Engineering Applications of Artificial Intelligence, 133*, Article 108147. https://doi.org/10.1016/j.engappai.2024.108147
 
Anthony Jnr, B. (2024). Artificial intelligence of things and distributed technologies as enablers for intelligent mobility services in smart cities: A survey. *Internet of Things, 28*, Article 101399. https://doi.org/10.1016/j.iot.2024.101399
 
Azad, A. K., Atkison, T., & Shah, A. F. M. S. (2024). A review on machine learning in intelligent transportation systems applications. *The Open Transportation Journal, 18*, Article e26671212330496. https://doi.org/10.2174/0126671212330496240821114216
 
Elassy, M., Al-Hattab, M., Takruri, M., & Badawi, S. (2024). Intelligent transportation systems for sustainable smart cities. *Transportation Engineering, 16*, Article 100252. https://doi.org/10.1016/j.treng.2024.100252
 
Jagatheesaperumal, S. K., Bibri, S. E., Huang, J., Rajapandian, J., & Parthiban, B. (2024). Artificial intelligence of things for smart cities: Advanced solutions for enhancing transportation safety. *Computational Urban Science, 4*, Article 10. https://doi.org/10.1007/s43762-024-00120-6
 
Lilhore, U. K., Imoize, A. L., Li, C.-T., Simaiya, S., Pani, S. K., Goyal, N., Kumar, A., & Lee, C.-C. (2022). Design and implementation of an ML and IoT based adaptive traffic-management system for smart cities. *Sensors, 22*(8), Article 2908. https://doi.org/10.3390/s22082908
 
Mukhopadhyay, S., Kumar, A., Gupta, J., Bhatnagar, A., Kantipudi, M. V. V. P., & Singh, M. (2024). A review and analysis of IoT enabled smart transportation using machine learning techniques. *International Journal of Transport Development and Integration, 8*(1), 61–77. https://doi.org/10.18280/ijtdi.080106
 
Oladimeji, D., Gupta, K., Kose, N. A., Gundogan, K., Ge, L., & Liang, F. (2023). Smart transportation: An overview of technologies and applications. *Sensors, 23*(8), Article 3880. https://doi.org/10.3390/s23083880
 
Saxena, R. R. (2024). *Artificial intelligence in traffic systems* (arXiv:2412.12046) [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2412.12046
 
Sayed, S. A., Abdel-Hamid, Y., & Hefny, H. A. (2023). Artificial intelligence-based traffic flow prediction: A comprehensive review. *Journal of Electrical Systems and Information Technology, 10*, Article 13. https://doi.org/10.1186/s43067-023-00081-6
 
