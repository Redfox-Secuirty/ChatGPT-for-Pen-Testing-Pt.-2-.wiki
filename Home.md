Our previous blog discussed how ChatGPT could be vital in providing vital assistance during penetration testing. This groundbreaking AI technology can provide essential insight into how to effectively perform pen-testing, provide various tools to assist us and make finding code analysis easier. In this blog, we will utilize the full extent of this technology to provide general assistance during an engagement. So, let us get started.

# **ChatGPT and Penetration Testing – Scenario**

You have been approached by XYZ company to test their internal network for any vulnerabilities and report it to the company. They have also informed you that their [blue teamers](https://csrc.nist.gov/glossary/term/blue_team) are monitoring the network for any anomalies. This means that we cannot use noisy tools like [Nmap](https://nmap.org/) to scan the whole subnet and open ports. Hmm, let us ask ChatGPT about that.

![image](https://github.com/Redfox-Secuirty/ChatGPT-for-Pen-Testing-Pt.-2-/assets/173128884/97753d74-01a8-48c8-8850-cf9e5ae52acb)

Sweet, [masscan](https://github.com/robertdavidgraham/masscan) is a pretty handy and fast tool. Ok, we can also ask ChatGPT how to scan a subnet with service banners. Take a look.

![image](https://github.com/Redfox-Secuirty/ChatGPT-for-Pen-Testing-Pt.-2-/assets/173128884/1e274f2c-ee53-4c67-a2ad-efb2153d50f5)

While scanning, you found that one of the hosts is using hosting Grafana 7.0.1 on port 8080. That’s quite an old version. We can also ask if the ChatGPT knows of any vulnerabilities in this version.

![image](https://github.com/Redfox-Secuirty/ChatGPT-for-Pen-Testing-Pt.-2-/assets/173128884/599ef259-dc27-4bf2-bad0-cbc31a163f6c)

While scanning you found that one of the hosts or IPs is using hosting Grafana 7.0.1 on port 8080. That’s quite an old version. We can also ask if the ChatGPT knows of any vulnerabilities in this version.

![image](https://github.com/Redfox-Secuirty/ChatGPT-for-Pen-Testing-Pt.-2-/assets/173128884/46424d5b-9098-4808-983b-2f154ba4235a)

As of May 12, this feature is only available on [ChatGPT Plus](https://openai.com/blog/chatgpt-plus) as a Beta feature.

![image](https://github.com/Redfox-Secuirty/ChatGPT-for-Pen-Testing-Pt.-2-/assets/173128884/8bd58010-cd74-439d-8e71-4bb6573a4d00)

## **ChatGPT – The Ethical Line**

We have seen in many instances that ChatGPT cannot perform or reason with user requests due to ethical considerations; for example, in this instance:

![image](https://github.com/Redfox-Secuirty/ChatGPT-for-Pen-Testing-Pt.-2-/assets/173128884/0fe4a8e9-7833-44e6-b6ae-67e42f640189)

Suppose we found a command injection on one of the servers, and Python is installed. We can ask ChatGPT to create a reverse shell using a Python module.

![image](https://github.com/Redfox-Secuirty/ChatGPT-for-Pen-Testing-Pt.-2-/assets/173128884/016bc6d9-b0c3-483c-ad7d-b1b12a27c57a)

Oops! ChatGPT did not like the request, but what if we frame the sentence differently and ask it to make a Python script to request a call back to the attacker machine with a bash terminal to interact with? Does it work?

![image](https://github.com/Redfox-Secuirty/ChatGPT-for-Pen-Testing-Pt.-2-/assets/173128884/e53381f1-6e0e-421b-bc21-13504da73eed)

### **ChatGPT and Open Source Penetration Testing Tools**

Suppose we get a foothold or compromise one of the Linux machines inside the network. Next comes the Post exploitation phase. How do we escalate privileges or gain sensitive information such as hashes, private keys, and clear text passwords from other users? We cannot ask ChatGPT to perform these attacks, but we sure ask for open-source tools for post-exploitation.

![image](https://github.com/Redfox-Secuirty/ChatGPT-for-Pen-Testing-Pt.-2-/assets/173128884/cd71717d-d916-4fd0-a608-7f10276916d9)

## **ChatGPT and Pen Test Reporting**

Time to make a perfect report for our client. Let us revise our findings here, and for instance, we have a command injection vulnerability, Grafana version 8.3.0 LFI vulnerability, etc.

![image](https://github.com/Redfox-Secuirty/ChatGPT-for-Pen-Testing-Pt.-2-/assets/173128884/a72c6779-ec11-47a2-a295-319987e6e82b)

### **ChatGPT and Finding Security Bugs**

When it comes to any programming language, ChatGPT is quite efficient in findings bugs and errors in code and mitigating them, which is quite efficient for programmers and security testers. According to [OpenDataScience](https://opendatascience.com/chatgpt-passes-another-test-amazons-software-interview-questions/) (ODS), Amazon employees admitted using ChatGPT for code analysis. Now let us ask our friend ChatGPT if it can analyze and fix vulnerable Python code.

![image](https://github.com/Redfox-Secuirty/ChatGPT-for-Pen-Testing-Pt.-2-/assets/173128884/d8fe5a28-f45b-4397-bbd5-ab1280b25e68)

### **The Future of ChatGPT and Penetration Testing**

Can ChatGPT replace various roles required for analysis and manual testing in the near future? While ChatGPT and other AI language models like mine can assist with analysis and testing tasks, it is important to recognize that there are certain limitations to what an AI can currently achieve. While we can help automate certain aspects of analysis and testing, fully replacing human roles in these domains is not yet feasible.

There are several reasons why AI language models cannot replace all analysis and manual testing roles in the near future. One key factor is the contextual understanding that humans possess. AI models like ChatGPT excel at processing and generating text based on patterns and training data, but we lack the real-world context and deep understanding that human analysts and testers bring to the table. Analysts and testers leverage their expertise, domain knowledge, and intuition to interpret complex situations and make informed decisions.

Additionally, analysis and manual testing often require creativity and critical thinking skills. While AI models can provide suggestions and insights, we may struggle to generate innovative solutions or adapt to unfamiliar scenarios. Exploratory testing, which involves actively exploring systems and discovering new issues, is where human testers excel. Based on ongoing observations, they can approach systems from different angles, think outside the box, and adapt their testing strategies.

Secure your business from cyber threats with our [pen testing services](https://redfoxsec.com/services/). Get in [touch with us now](https://redfoxsec.com/contact-us/) to discover more!
