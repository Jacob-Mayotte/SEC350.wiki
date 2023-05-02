Cole Davis-Brand & Jacob Mayotte
### Threat Actor Introduction

Black Basta, the Russian speaking threat group conducts sophisticated ransomware attacks specifically against English speaking countries for financial gain. The modern aged threat group not only executes ransomware as a service on a victim's network, they as well exfiltrate the data and will post it onto the cybercrime marketplace they host (If the victim refuses/cannot pay said ransom). As stated by the [_Health Sector Cybercrime Coordination Center_](https://www.hhs.gov/sites/default/files/black-basta-threat-profile.pdf), "The level of sophistication by its proficient ransomware operators, and reluctance to recruit or advertise on Dark Web forums, supports why many suspect the nascent Black Basta may even be a rebrand of the Russian-speaking RaaS threat group Conti, or also linked to other Russian-speaking cyber threat groups. Previous HC3 Analyst Notes on Conti and BlackMatter even reinforce the similar tactics, techniques, and procedures (TTPs) shared with Black Basta. (HC3)" 

On March 15th, 2023, Black Basta successfully executed their Ransomware on _Yellow Pages Canada_. _Yellow Pages Canada_ was unaware of the threat groups activity until Black Basta created a post on their newsite, which was reported by the Threat Intelligence Analyst _[Dominic Alvieri](https://twitter.com/AlvieriD/status/1649592743683842048)_: 

![image](https://user-images.githubusercontent.com/71035380/235753961-fc117923-e20d-40a1-8188-9f999055887e.png)

- (Screenshot above is  _[Dominic Alvieri](https://twitter.com/AlvieriD/status/1649592743683842048)_ original tweet)

![image](https://user-images.githubusercontent.com/71035380/235754724-1aae99c6-2a25-4645-afe9-dacb229d8ad7.png)

- (Screenshot above is one of the original photographs' from _[Dominic Alvieri](https://twitter.com/AlvieriD/status/1649592743683842048)_ original tweet)

[BleepingComputer](https://www.bleepingcomputer.com/news/security/yellow-pages-canada-confirms-cyber-attack-as-black-basta-leaks-data/) was motivated to analyze Black Basta's update about their activity on _Yellow Pages Canada_, and concluded: "BleepingComputer analyzed Black Basta's online post and can confirm the ransomware group has leaked a sample of sensitive documents exposing personal information. These include and are not limited to:

- ID documents (such as scans of passports and driver licenses) exposing people's date of birth and address
- Tax documents—exposing Social Insurance Number (SIN)
- Sales and purchase agreements
- 'Accounts Receivable' spreadsheet dated February 28, 2023
- Budget and debt forecast dated December 2022
"Yellow Pages was recently the victim of a cyber attack," Franco Sciannamblo, YP's Senior Vice President Chief Financial Officer confirmed in a statement to BleepingComputer."

This recent incident is a perfect example of Black Basta and how the function as cybercriminals. The group uses a double extortion attack, combining ransomware and data exfiltration to pressure victims into paying ransom, or to sell on dark web marketplaces. They tend to target construction and manufacturing industries, but also has been observed targeting critical infrastructure including public and private health care. The cyber attackers are using sophisticated tactics, techniques, and procedures, and elevate tools like QakBot (A.k.a QBot) & Cobalt Strike to conduct their cybercrime.

### Threat Actor TTPs

### Detection Techniques
### Build Documentation
### Sources
- Alvieri, Dominic. “Black Basta Posts Yellow Pages Canada. Pic.twitter.com/rd0knboagr.” Twitter, Twitter, 22 Apr. 2023, https://twitter.com/AlvieriD/status/1649592743683842048. 

- HC3. “202303151200 Black Basta Threat Profile Tlpclear - Hhs.gov.” Https://Www.hhs.gov/about/Agencies/Asa/Ocio/hc3/Index.html, 15 Mar. 2023, https://www.hhs.gov/sites/default/files/black-basta-threat-profile.pdf. 

- Sharma, Ax. “Yellow Pages Canada Confirms Cyber Attack as Black Basta Leaks Data.” BleepingComputer, BleepingComputer, 25 Apr. 2023, https://www.bleepingcomputer.com/news/security/yellow-pages-canada-confirms-cyber-attack-as-black-basta-leaks-data/. 

### Roles and Responsibilities