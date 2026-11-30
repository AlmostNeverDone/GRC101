# Post-Incident Cloud Risk Register: <br/>Lessons Learned from the Code Spaces Breach

雲端事件後風險登錄表：Code Spaces 入侵事件的經驗教訓

<br/>

---------

<h2>Outline｜專題簡介</h2>

In June 2014, Code Spaces, a company offering cloud-hosted code repositories, was hit by a DDoS attack combined with a ransom demand. The attacker had gained access to the AWS console that controlled all of the company's infrastructure, including its backups. When Code Spaces began its incident response, the attacker deleted production data, backups and machine configurations within about twelve hours, and the company was unable to continue operating.

2014 年 6 月，提供雲端程式碼儲存庫服務的 Code Spaces 遭受結合贖金要求的 DDoS 攻擊。攻擊者已取得控管該公司所有基礎架構 (包括備份) 的 AWS 主控台存取權。Code Spaces 開始執行事件應變後，攻擊者在約十二小時內刪除了正式環境資料、備份與主機設定，該公司最終無法繼續營運。

This project treats the breach as a post-incident review and builds a risk register for a comparable SaaS provider running entirely on a single cloud account. The register identifies eight risks, scores each with a 5×5 likelihood and impact model, assigns treatment, controls, owners and review dates, and maps every control to ISO/IEC 27001:2022 Annex A and NIST CSF 2.0. Ratings are a portfolio assessment based on public reporting of the incident, not data from the company.

本專題將此事件視為事後檢討，為一家完全運行於單一雲端帳號的同類型 SaaS 服務商建立風險登錄表。登錄表識別八項風險，以 5×5 可能性與衝擊模型評分，指定處理方式、控制措施、負責人與審查日期，並將每項控制對應至 ISO/IEC 27001:2022 附錄 A 與 NIST CSF 2.0。風險評級為依據事件公開報導所做的作品集評估，並非來自該公司的資料。

The register was developed in four versions. A five-risk baseline was translated into a bilingual version, reviewed for errors such as controls that did not match their risks and effectiveness ratings without evidence, and then expanded into the final register with scoring formulas and inherent and residual heat maps.

登錄表共歷經四個版本：先將五項風險的初版翻譯為英中對照版本，再檢查其中的錯誤，例如控制措施與風險不相符、缺乏證據卻評為有效等，最後擴充為具備評分公式與固有、殘餘風險熱圖的完整登錄表。

<br/>

---------

<h2>Key Learning Outcomes｜主要學習成果</h2>

* Analyse a real cloud breach and translate its root causes into register entries<br/>
分析真實雲端入侵事件，並將其根本原因轉化為風險登錄項目

* Separate risk events from their causes so that each control addresses the actual weakness<br/>
區分風險事件與其原因，使每項控制措施都針對實際弱點

* Score risks with a 5×5 likelihood and impact model and defined rating bands<br/>
以 5×5 可能性與衝擊模型及明確的評級區間進行風險評分

* Select treatment options and classify controls as preventive, detective, corrective or directive<br/>
選擇風險處理方式，並將控制措施分類為預防性、偵測性、矯正性或指導性

* Map controls to ISO/IEC 27001:2022 Annex A and NIST CSF 2.0<br/>
將控制措施對應至 ISO/IEC 27001:2022 附錄 A 與 NIST CSF 2.0

* Assign risk owners, implementation status and review dates for ongoing tracking<br/>
指定風險負責人、執行狀態與審查日期，以利持續追蹤

* Compare inherent and residual risk using heat maps built with Excel formulas<br/>
使用以 Excel 公式建立的熱圖比較固有風險與殘餘風險

* Review an existing register for quality issues and document every correction<br/>
檢查既有登錄表的品質問題，並記錄每一項修正

<br/>

---------

<h2>Tools and Concepts Covered｜涵蓋工具與概念</h2>

| Category (分類)                                      | Tools / Concepts (工具 / 概念)       |
| ------------------------------------------------ | ------------------------------ |
| Risk Documentation <br/>風險文件                    | Microsoft Excel <br/>試算表軟體 |
| Risk Management <br/>風險管理                       | Risk Register, Inherent and Residual Risk <br/>風險登錄表、固有與殘餘風險 |
| Risk Scoring <br/>風險評分                          | 5×5 Likelihood × Impact Matrix <br/>5×5 可能性 × 衝擊矩陣 |
| Risk Visualisation <br/>風險視覺化                  | Heat Map (COUNTIFS), Conditional Formatting <br/>熱圖 (COUNTIFS)、條件式格式設定 |
| Risk Treatment <br/>風險處理                        | Mitigate, Accept Residual Risk <br/>降低風險、接受殘餘風險 |
| Control Classification <br/>控制分類                | Preventive, Detective, Corrective, Directive <br/>預防性、偵測性、矯正性、指導性 |
| Control Framework <br/>控制框架                     | ISO/IEC 27001:2022 Annex A <br/>ISO/IEC 27001:2022 附錄 A |
| Cybersecurity Framework <br/>資安框架               | NIST CSF 2.0 <br/>NIST 網路安全框架 2.0 |
| Cloud Security <br/>雲端安全                        | Shared Responsibility Model, Root Account Protection <br/>共同責任模型、Root 帳號保護 |
| Identity Security <br/>身分安全                     | MFA, Least Privilege, Separation of Duties <br/>多重要素驗證 (MFA)、最小權限、職責分離 |
| Data Resilience <br/>資料韌性                       | Isolated and Immutable Backups, 3-2-1 Rule <br/>隔離且不可變更的備份、3-2-1 原則 |
| Incident Response <br/>事件應變                     | Extortion Playbook, Break-Glass Account, Tabletop Exercise <br/>勒索應變劇本、緊急存取帳號、桌上演練 |
| Risk Governance <br/>風險治理                       | Risk Ownership, Review Cycle, Independent Review <br/>風險負責制、審查週期、獨立審查 |

<br/>

---------

<h2>Materials and Methods｜材料與方法</h2>

[Environment]

* Microsoft Excel<br/>
試算表軟體

* ISO/IEC 27001:2022 Annex A<br/>
資訊安全控制措施

* NIST Cybersecurity Framework 2.0<br/>
NIST 網路安全框架 2.0

* Code Spaces breach case study, 2014<br/>
Code Spaces 入侵事件個案

[Tasks]

* Identify Risks and Score Inherent Risk<br/>
識別風險並評估固有風險

* Define Risk Treatment and Map Controls to Frameworks<br/>
制定風險處理並對應控制框架

* Set Residual Risk Targets, Owners and Review Dates<br/>
設定殘餘風險目標、負責人與審查日期

* Build Inherent and Residual Risk Heat Maps<br/>
建立固有與殘餘風險熱圖

<br/>

---------

<h2>Practice｜實踐</h2>

<p align="center">
<b>Task 1: Risk Identification and Inherent Risk Scoring<br/> (風險識別與固有風險評分)</b><br/>
<img src="https://i.imgur.com/xRrp3fS.jpeg" height="80%" width="80%" alt="Risk Identification and Inherent Risk Scoring"/>
<br />
* Identified eight risks from the breach across identity, backup, third-party resilience, monitoring, <br/>incident response, configuration and governance, recording each risk event separately from its cause.<br/>
從事件中識別八項風險，涵蓋身分、備份、第三方韌性、監控、事件應變、組態與治理，<br/>並將每項風險事件與其原因分開記錄<br/>
<br />
* Scored inherent risk as likelihood × impact on a 1-5 scale; seven of the eight risks rated High, <br/>led by console takeover, a single all-powerful admin account and backups held in the production account.<br/>
以 1-5 等級計算可能性 × 衝擊作為固有風險分數；八項風險中有七項評為高風險，<br/>其中以主控台遭接管、單一全權管理員帳號及備份存放於正式環境帳號最為嚴重<br/>
<br />
<br />
<b>Task 2: Risk Treatment and Framework Mapping<br/> (風險處理與框架對應)</b><br/>
<img src="https://i.imgur.com/Docrgdl.jpeg" height="80%" width="80%" alt="Risk Treatment and Framework Mapping"/>
<br />
* Defined a treatment and specific controls for each risk, classifying each control as preventive, <br/>detective, corrective or directive.<br/>
為每項風險制定處理方式與具體控制措施，並將控制分類為預防性、偵測性、矯正性或指導性<br/>
<br />
* Mapped every control to ISO/IEC 27001:2022 Annex A and NIST CSF 2.0 to show how the response <br/>aligns with recognised frameworks.<br/>
將每項控制對應至 ISO/IEC 27001:2022 附錄 A 與 NIST CSF 2.0，說明應變措施如何與公認框架一致<br/>
<br />
<br />
<b>Task 3: Residual Risk, Ownership and Review<br/> (殘餘風險、負責人與審查)</b><br/>
<img src="https://i.imgur.com/cUOzGz4.jpeg" height="80%" width="80%" alt="Residual Risk, Ownership and Review"/>
<br />
* Set target residual ratings for each risk once its controls are in place; no risk remains High, <br/>and three remain Medium for the owner to accept.<br/>
設定控制措施落實後的殘餘風險目標評級；所有風險皆已降至高風險以下，<br/>其中三項維持中風險，由風險負責人接受<br/>
<br />
* Assigned a risk owner, implementation status and review date to each risk, <br/>with High inherent risks reviewed first.<br/>
為每項風險指定負責人、執行狀態與審查日期，並優先審查固有風險為高的項目<br/>
<br />
<br />
<b>Task 4-1: Inherent Risk Heat Map<br/> (固有風險熱圖)</b><br/>
<img src="https://i.imgur.com/oYDgcw4.jpeg" height="80%" width="80%" alt="Inherent Risk Heat Map"/>
<br />
* Built a 5×5 heat map with COUNTIFS formulas that update automatically when likelihood or impact <br/>ratings change; before treatment, all eight risks sit in the upper-right area.<br/>
以 COUNTIFS 公式建立 5×5 熱圖，可隨可能性或衝擊評分變動自動更新；<br/>處理前八項風險全部集中於右上區域<br/>
<br />
<br />
<b>Task 4-2: Residual Risk Heat Map<br/> (殘餘風險熱圖)</b><br/>
<img src="https://i.imgur.com/PsQwcr5.jpeg" height="80%" width="80%" alt="Residual Risk Heat Map"/>
<br />
* After treatment, the risks shift toward lower likelihood, showing that most controls reduce the chance of <br/>compromise while severe impact remains possible if a control fails.<br/>
處理後風險移向較低的可能性，顯示多數控制措施降低的是遭入侵的機率，<br/>但若控制失效，仍可能造成嚴重衝擊<br/>
<br />
* Documented the likelihood scale, impact scale and rating bands beside the heat maps <br/>so every score can be traced to defined criteria.<br/>
在熱圖旁記錄可能性等級、衝擊等級與評級區間，使每個分數都能追溯至明確的判定準則<br/>
<br />
<br />
</p>

---------

<h2>Results｜專題結論</h2>

This project produced a post-incident risk register for a cloud-hosted service modelled on the Code Spaces breach. Eight risks were identified and scored, and seven were rated High before treatment. With the planned controls in place, five fall to Low and three remain Medium as accepted residual risk.

本專題以 Code Spaces 入侵事件為原型，為雲端服務商建立事後風險登錄表。共識別並評估八項風險，其中七項在處理前評為高風險；在規劃的控制措施落實後，五項降為低風險，三項維持中風險並作為已接受的殘餘風險。

The three highest inherent risks, each scored 20, are the ones that turned a breach into the end of the business. How the attacker obtained console access was never made public, so the register treats console access protected by a password alone as the entry risk (R-01). Once inside, a single administrator account could delete every resource (R-02), and backups held in the same account as production were deleted along with it (R-03). The recommended actions are phishing-resistant MFA with protected root credentials, role-based accounts with approval for destructive actions, and isolated, immutable backups that follow the 3-2-1 rule.

三項固有風險最高的項目 (分數皆為 20)，正是讓一起入侵事件演變為公司結束營運的關鍵。攻擊者如何取得主控台存取權從未公開，因此登錄表將僅以密碼保護的主控台存取列為入侵風險 (R-01)；一旦遭入侵，單一管理員帳號即可刪除所有資源 (R-02)，而與正式環境位於同一帳號的備份也隨之遭到刪除 (R-03)。建議措施為搭配 root 憑證保護的抗釣魚 MFA、對破壞性操作設有核准機制的角色型帳號，以及遵循 3-2-1 原則的隔離且不可變更備份。

The residual Medium risks are console takeover, dependence on a single cloud provider and a response plan that could provoke the attacker. These remain Medium because their impact stays high even when the likelihood falls, so each has a named owner who formally accepts the residual risk and reviews it every quarter.

殘餘風險為中的項目包括主控台遭接管、依賴單一雲端供應商，以及可能激怒攻擊者的應變計畫。這些風險即使可能性下降，衝擊仍然偏高，因此皆由具名負責人正式接受殘餘風險，並每季審查。

<br />
<br />

---------

<h2>Security Insight｜安全洞察</h2>

Code Spaces described its storage as fully redundant, but every copy of its data was reachable through the same AWS control panel. Redundancy only protects data when the copies are independent, and a backup that the same credentials can delete is just another copy of the same risk.

Code Spaces 宣稱其儲存架構具備完整備援，但所有資料副本都能透過同一個 AWS 控制台存取。備援只有在副本彼此獨立時才能保護資料；能被相同憑證刪除的備份，只是同一風險的另一個副本。

The breach also shows how the shared responsibility model works in practice. AWS did not fail; the customer's choices about identity, privileges and backup location decided the outcome. Moving to the cloud transfers infrastructure operations, not accountability for how the account is secured.

此事件也說明了共同責任模型在實務上的意義。AWS 本身並未失效，決定結果的是客戶在身分、權限與備份位置上的選擇。遷移至雲端轉移的是基礎架構的維運工作，而非帳號安全的責任。

Incident response plans usually assume the attacker has already left. Here, the attacker was watching, and visible containment steps led directly to the destruction of data. Planning for extortion means preparing an out-of-band way to remove the attacker's access in a single step before making other visible changes.

事件應變計畫通常假設攻擊者已經離開，但在本案中攻擊者仍在觀察，可被察覺的圍堵行動直接導致資料遭到銷毀。針對勒索情境的規劃，代表必須預先準備帶外管道，在進行其他可見變更之前一次移除攻擊者的存取權。

Reviewing the original register showed that a risk register can look complete and still be wrong. A control can address a different weakness from the risk beside it, and a rating of Effective means little without evidence that the control has operated. Checking each control against the cause it is meant to treat is as important as listing the risks themselves.

檢查初版登錄表的過程顯示，風險登錄表即使看似完整，內容仍可能有誤：控制措施可能針對的是與該風險不同的弱點，而缺乏控制實際運作證據的「有效」評級意義有限。逐一確認每項控制是否對應其應處理的原因，與列出風險本身同樣重要。

<br />
<br />

---------

<h2>Reference｜參考</h2>

* [UniSQ] [CSC6711 Cloud Security](https://handbook-guide.unisq.edu.au/course/2026/CSC6711)<br/>
* [ISO] [ISO/IEC 27001:2022 Information security management systems](https://www.iso.org/standard/27001)<br/>
* [NIST] [The NIST Cybersecurity Framework (CSF) 2.0](https://doi.org/10.6028/NIST.CSWP.29)<br/>
* [InfoWorld] [Murder in the Amazon cloud (Venezia, 2014)](https://www.infoworld.com/article/2608076/murder-in-the-amazon-cloud.html)<br/>
* [PCWorld] [Hacker puts 'full redundancy' code-hosting firm out of business (Constantin, 2014)](https://www.pcworld.com/article/2365602/hacker-puts-full-redundancy-codehosting-firm-out-of-business.html)<br/>
<br/>
