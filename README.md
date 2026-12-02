<a id="readme-top"></a>

<div align="center">

<a href="https://github.com/syedtaj7/windows-security-dashboard"><img src="docs/readme/hero.svg" width="100%" alt="Windows Security Dashboard: Turn raw Windows logs and scan output into charts you can read"></a>

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">&nbsp;<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">&nbsp;<img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" alt="Plotly">

Upload a text export from Windows and get a readable dashboard instead of a wall of log lines.<br>Pairs with **[agent-less-vulnerability-detection](https://github.com/syedtaj7/agent-less-vulnerability-detection)**, which collects the data.

[**Features**](#-features) · [**How it works**](#-how-it-works) · [**Quick start**](#-quick-start)

</div>

<img src="docs/readme/divider.svg" width="100%" alt="">

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 📜 Event log viewer
Parses Event Viewer exports into a table of Event ID, log name, source, date, level and description.

</td>
<td width="50%" valign="top">

### 📊 Charts that matter
Events per level, events per source and the most frequent Event IDs, drawn with Matplotlib and Plotly.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛡️ Vulnerability dashboard
Windows updates, antivirus and Defender status, open ports, weak passwords, critical patches and outdated software.

</td>
<td width="50%" valign="top">

### 🌐 Network scan view
Splits a scan report into sections and shows each one as its own table.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🖥️ System info view
OS, hardware and configuration details laid out section by section.

</td>
<td width="50%" valign="top">

### 🔤 Any encoding
Detects the file's text encoding with chardet, so UTF-16 exports from Windows load too.

</td>
</tr>
</table>

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🧭 How it works

```mermaid
flowchart LR
  A[Windows PC]:::a -->|Event Viewer export / scan output| B[(.txt file)]:::b
  B --> C[Upload in Streamlit]:::a
  C --> D{Which report?}:::b
  D -->|Events| E[Levels · Sources · Top IDs]:::a
  D -->|Vulnerabilities| F[Updates · AV · Ports · Patches]:::a
  D -->|Network / System| G[Section tables]:::a
  classDef a fill:#3b82f622,stroke:#3b82f6
  classDef b fill:#22d3ee22,stroke:#22d3ee
```

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🚀 Quick start

```bash
git clone https://github.com/syedtaj7/windows-security-dashboard
cd windows-security-dashboard
pip install streamlit pandas plotly chardet streamlit-option-menu networkx matplotlib numpy
streamlit run test.py
```

Then pick a report type in the sidebar and upload a `.txt` export.

<details>
<summary><b>📁 Project structure</b></summary>

<br>

```text
test.py  # the whole Streamlit app
```

</details>

<details>
<summary><b>🧱 Tech stack</b></summary>

<br>

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
<img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
<img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" alt="Plotly">
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" alt="Matplotlib">
</p>

</details>


<img src="docs/readme/divider.svg" width="100%" alt="">

<div align="center">
<sub>Made by <a href="https://github.com/syedtaj7">@syedtaj7</a> · <a href="#readme-top">Back to top ↑</a></sub>
</div>
