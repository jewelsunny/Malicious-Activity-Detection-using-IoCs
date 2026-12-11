# Detect Malicious Activities using Indicators of Compromise (IOCs)
## ABSTRACT
In this digitalized world, cybersecurity has many threats, and maintaining a secured network or system is very challenging. The main menace of cybersecurity is malware. Malware over the years has advanced into many forms and patterns to attack an organization or a network. Our main objective in this project is to detect the malicious activities that have attacked a system with the help of indicators of compromise. Throughout the project, scalability, efficiency, and accuracy considerations are paramount. Moreover, our project highlights the importance of generating indicators of compromise (IOC) and using them to identify malware in a network, thus improving detection capacity, safeguarding the environment, and achieving a faster response. At the end of our research, we try to better understand indicators of compromise and their functionalities. In conclusion, this project report comprehensively explores detecting malicious activity through IOCs. It contributes to the advancement of cybersecurity measures and underscores the necessity of staying ahead in the ever-changing landscape of cyber threats.

## 1. INTRODUCTION
Cybersecurity is about protecting the digital world from threats such as malware, hackers, and data breaches. Among the malware threats are very common and effective. However, there are a number of general principles that can be applied to protect against those threats.

#### 1.1 MALICIOUS ACTIVITIES
They are programs or files that are intended to harm a server, network, or computer. Depending on their unique set of behaviors and goals, malware can be classified into different types. But all the malware carries some common features, such as:
- Malware spreads in a system by exploiting the weakness of the system.
- Once entered, malware would find ways to infiltrate the system's defence mechanism.
- It also finds ways to maintain its presence in the system.
- Malware tends to gather information from the infected system, such as user data, system configuration, or network traffic.
- Malware tries to damage the system it is infecting.
Our study focuses on detecting such malicious activities with the help of IOCs.

#### 1.2  INDICATORS OF COMPROMISE (IoCs)
Indicators of compromise or IOCs are digital clues or signs that indicate that a system or a network may have been compromised by a cyber threat. IOCs give digital footprints and help identify their perpetrators' methods and identity. They are also used to study how a network could be made secure and assess the aspects of a security breach. Additionally, IOCs serve as forensic evidence of potential intrusion on a host system or network. Some examples of IOCs are as follows.
- Unusual traffic going in and out of the network.
- Unknown files, applications, and processes in the system
- Suspicious activity in administrator or privileged accounts
- Irregular activities such as traffic in countries an organization doesn’t do business with
- Dubious logins, access, and other network activities that indicate probing or brute force attacks.
- Anomalous spikes of requests and read volume in company files.
- Network traffic that traverses in unusually used ports.
- Tampered files, Domain Name Servers (DNS), registry configurations, and changes in system settings, including those in mobile devices.
- Large amounts of compressed files and data are unexplainably found in locations where they shouldn’t be.

In our research, we have utilized some open-source tools and sources to collect IOCs and to determine how they be used to identify malicious software.

#### 1.3 TYPES OF INDICATORS OF COMPROMISE
#### 1.3.1. Network
Unusual traffic patterns, connections to malicious IP addresses or domains, or other indications of questionable activity on a network are examples of network intrusions. These IOCs can be found using network monitoring tools, intrusion detection systems (IDS), and security information and event management (SIEM) systems.

#### 1.3.2. Host Based
These consist of anomalous file behavior, system configuration settings alterations, and further questionable actions on a machine or system. Your company can identify host-based IOCs with endpoint detection and response (EDR), extended detection and response (XDR), and other endpoint security solutions.

#### 1.3.3. File Based
Malicious system files or malware are suggested by file-based indicators of compromise. Filenames, paths, and suspicious hashes are a few instances of file-based IOCs. The most popular methods for finding file-based IOCs are sandboxing and EDR tools.

#### 1.3.4. Behavioural
Suspicious user behavior on a system or network is indicated by behavioral indicators of compromise, such as repeated unsuccessful login attempts or odd login times. To find behavioral IOCs, leverage user monitoring technologies like user and entity behavior analytics (UEBA) solutions.

## 2. MATERIALS AND METHODS
Materials used for our study:
- PC with internet connection
- OpenIOC version 1.1
- Carbanak malware
- YarGen Tool

Here, we are using the IOC editor tool, a free tool with an interface for managing and manipulating IOCs. We use OpenIOC 1.1 which is developed by FireEye.

Suppose an IOC editor is used in the case of a malware attack and the need to extract the IOCs from it. To create an IOC, the below methods must be followed,
1. From the File menu, select the new indicator.
2. Here, we can add IOCs like date, time, size, hash, etc.
3. This is saved in .ioc format.

It is shown in the screenshot below.

<img width="1212" height="848" alt="interface of OpenIoC" src="https://github.com/user-attachments/assets/5bf55f5e-c61d-400d-907d-c50099d9ab9a" />

### 2.1  IOC COMPONENTS
In an IOC, three main components are present: metadata, references, and the definition.

#### 2.1.1 IOC Metadata
IOC metadata includes details such as the IOC's author (jsmith@domain.tld), its name (Evil.exe (BACKDOOR), and a summary along with date of creation and date of modification. An example is shown in [Fig 2]

<img width="854" height="273" alt="IoCmetadata" src="https://github.com/user-attachments/assets/37e10d0b-70b5-461e-8f75-4b6876f80fb8" />

#### 2.1.2 References
References can find details about an investigation or case number, comments, and details about the IOC's maturity, such as Alpha, Beta, Release, etc., within the IOC, shown in [Fig 3]. One can use this information to better understand the IOC's place in your threat intelligence library. A typical application of references is to link an IOC to a specific threat group. Removing specific references from IOCs is a frequent occurrence when sharing IOCs with outside parties. 

<img width="435" height="125" alt="Reference" src="https://github.com/user-attachments/assets/8830ac21-996e-408f-a522-627571d38c43" />

#### 2.1.3 Definition
This is the information contained in the IOC, which includes the artifacts that an investigator has chosen to include in the IOC. These might be anything from a file's MD5 to a registry path or something from process memory, which is shown in [Fig 4]. Indicators are listed individually inside the definition or combined into phrases with two terms and a Boolean logic of some kind.

<img width="379" height="121" alt="IoCdef" src="https://github.com/user-attachments/assets/3f3f1b4a-0721-413d-a9de-442c391a461f" />

#### 2.2 OTX & IOC
For this purpose, we use Carbanak Malware, which is downloaded from OTX (Open Threat Exchange) platform named Alien Vault (AT and T Cybersecurity) and then gather it’s IOC’s as shown in [Fig 5].
Carbanak malware is a notorious banking trojan that emerged around 2014. Carbanak attacks are mainly operated through phishing emails or other social engineering tactics.

<img width="1381" height="445" alt="OTXplatform" src="https://github.com/user-attachments/assets/280d5f6f-b1b0-4f2b-aabb-8675af3da1c6" />

## 3. Tools
### 3.1 IOC Editor
#### 3.1.1. Creating a sample IOC using IOC editor
IOC Editor is one of the tools we explored in this project. Using this free tool, you can manage data and manipulate IOC logical structures.
IOCs can also be constructed manually. An IOC editor is more beneficial to you if you happen to have malware on your hands and you are required to extract IOCs from it. We have taken a sample malware; lets create its IOC:
- Goto file — new — indicator.

<img width="610" height="261" alt="creatingIoC" src="https://github.com/user-attachments/assets/2e0249bd-e3de-4114-87a2-f4e5061b7030" />

We are creating an IOC of a picture of dog, by using its properties, let's include a few IOCs, such as the hash, date, and time size, as shown in [fig 7].

<img width="1448" height="850" alt="addIoCproperties" src="https://github.com/user-attachments/assets/1f40fc4d-3c4c-40a3-b9f6-dcb1b3af8bbe" />

IOC can be inserted using this approach, as shown in [Fig 8] below, and it will be saved in the .ioc format, as shown in [Fig 9].

<img width="1212" height="848" alt="addeditemsinIoC" src="https://github.com/user-attachments/assets/a7d96e72-eab3-4d29-b5c9-d5b2250a0488" />

<img width="894" height="233" alt="saveIoC" src="https://github.com/user-attachments/assets/9e054d46-7ccc-451c-8625-9487a5f350f8" />

#### 3.1.2 Opening Carbanak Malware using OpenIOC
After downloading, the Carbanak malware file is saved to the specified folder, as shown in [Fig 10]. IOCs are.xml documents that aid security experts in gathering a variety of threat intelligence, such as properties of malicious files, traits of registry modifications, and memory artifacts. You can use the IOC editor to open it.

<img width="1072" height="344" alt="CarbanakFile" src="https://github.com/user-attachments/assets/e62b0330-37a4-411f-835b-9f297902c074" />

We can see the IOC components of Carbanak Malware and the Items that are added for the Yara rules to set. IOCs have been loaded and saved, as can be seen in the [Fig 11].

<img width="1380" height="766" alt="Carbanakfileloaded" src="https://github.com/user-attachments/assets/2e1a39e7-3006-47ae-8114-7f4f575009d5" />

### 3.2 Yara & Yara Rules
YARA rules, short for “Yet Another Recursive Acronym”. YARA was first created by Victor Manuel Alvarez to aid malware researchers in identifying and categorizing malware samples. Since then, it has developed into a flexible tool that is used by professionals in cybersecurity all around the world. YARA rules are written in a simple syntax that makes them accessible to both beginners and experienced security professionals.

YARA helps malware researchers identify and categorize samples. Using textual or binary patterns, YARA may characterize malware families. It's an effective program that can find many different types of malware, such as trojans, worms, viruses, and ransomware. YARA can be accessed via the command-line interface or from Python scripts using the Yara-python extension.

#### 3.2.1 Writing Yara Rules
A YARA rule is a programming language that identifies patterns in a malware sample by defining a number of variables. Depending on the rule, it can be used to successfully identify malware if some or all the conditions are met.

The syntax of YARA rules is relatively simple and straightforward. Each rule consists of the following elements:
- Rule name: The name of the rule, which should be descriptive of what the rule is intended to do.
- Strings: Strings that must be present in the file for the rule to match.
- Files: File paths that must be present in the file for the rule to match.
- Registry keys: Registry keys that must be present in the file for the rule to match.
- Conditions: Conditions that must be met for the rule to match.

**Sample YARA Rule** <br/>

rule silent_banker : banker 

{

    meta:
        description = "This is just an example"
        threat_level = 3
        in_the_wild = true

    strings:
        $a = {6A 40 68 00 30 00 00 6A 14 8D 91}
        $b = {8D 4D B0 2B C1 83 C0 27 99 6A 4E 59 F7 F9}
        $c = "UVODFRYSIHLNWPEJXQZAKCBGMT"

    condition:
        $a or $b or $c
}

### 3.3 YarGen 
Manually writing Yara rules often means writing rules that are either too specific or too vague or it can be time-consuming. For such circumstances we use YarGen. YarGen is a generator for YARA rules. It is a command-line tool that generates YARA rules from a set of inputs. It is designed to be easy to use and provides a quick way to create YARA rules. It also supports dynamic rule generation for more complex cases.

YarGen works by extracting strings and opcodes from malware samples. These strings and opcodes are then compared to a database of known goodware strings and opcodes. Any strings or opcodes that are not found in the goodware database are suspicious and are added to the YARA rule.

#### 3.3.1 Use Cases for YarGen
YarGen can be used for a variety of purposes, including:
- Rapid malware analysis: YarGen can be used to quickly generate YARA rules for new malware samples, which can help security analysts identify and classify the malware.
- Automated malware detection: YarGen can be used to automatically generate YARA rules for a library of malware samples, which can then be used to scan for malware on a network or in a file system.
- Malware research: YarGen can be used to generate YARA rules for specific malware families or techniques, which can help security researchers to better understand the malware.

## 4. RESULTS
To do this, we simply need to run the command in the Powershell, highlighted in red, and specify the malware folder, as shown in the [fig 12] below.

<img width="1688" height="775" alt="commandspecifymalwarefolder" src="https://github.com/user-attachments/assets/4fa9bfe9-612a-4799-9622-025aec6529d7" />

Rules will be created automatically that contain IOC’s file. The rules will be saved in the file named yargen_rules.yar, as shown in the [fig 13] below.

<img width="1209" height="530" alt="yararulesautocreated" src="https://github.com/user-attachments/assets/5f1e0afc-6bd7-40e8-a237-c2df3081cfe6" />

Run the command below, highlighted in red. The Yara rule set conditions to find the malicious file in the Carbanak Malware IOC. In the [fig 14], the Yara Rule set description, we can see the IOC specified.

<img width="1691" height="789" alt="concatfiles" src="https://github.com/user-attachments/assets/2dd73a60-eb14-42ab-ac85-df8bc84bdf76" />


Now that these rules have been established, Yara identified the malicious file in the IOC, as shown in the fig[15]. The malicious file is *sig_54e7610d13432a12badec7e5*.

<img width="1696" height="790" alt="malwarefound" src="https://github.com/user-attachments/assets/3bc085c1-7fc3-400c-96de-3b75c599814d" />

The above screenshots show the use of YarGen and Yara rules. This allows us to pinpoint our malicious file.

### 5. Conclusion
Threat researchers and defenders can immediately utilize the obtained IOCs to swiftly identify malicious files on their networks. YarGen is a powerful and versatile tool that can be used to generate YARA rules for a wide variety of malware. Its ease of use, accuracy, efficiency, and scalability make it a valuable tool for security professionals of all levels. 

Also, Yara rules can use collected IOCs to identify malicious files in the environment in conjunction with the YaraGen Tool. Yara rules can be used to detect known malware, as well as to detect new malware variants. It can also be used to identify false positives and false negatives. Finally, Yara rules can be used to enforce security policies.
