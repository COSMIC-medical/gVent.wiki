Welcome to the gVent wiki!

This will serve as an index of all our documentation. 

# Meetings 
Weekly meetings take place Mondays at 6pm PST. 
Find the link in the [meeting minutes](https://docs.google.com/document/d/1I3m-S58CBjL2fLLxbZYGcumUeRPImgZENIGIgQI3JVQ/edit)
- Platform Team meetings occur (at the same link) Wednesdays 1-3 PST. 
- Application Team meetings occur Fridays 5pm PST.

# Slack channel for communication:
- [COSMIC Slack Channel](https://miro.com/app/board/o9J_ks7EbeI=/)
-> Join #project_gravity_ventilator

# General Google Drive
https://drive.google.com/drive/u/1/folders/1iphVDwqOe_yBF9of_Anlv7zyla6kBE6G

# CSL Documentation
- [Project Plan](https://docs.google.com/spreadsheets/d/1YsZUbRmYDCPwwIIM6fSxYD-aZ789jp9R2RNUu-nhFHY/edit)
- [Architecture: Levels of Abstraction](https://drive.google.com/file/d/1aIh-ru0jhxrOVTDjlhk_ZzPYMDhIzuLn/view?usp=sharing)

### Super-high-level overview of Architecture
```mermaid
graph TD;
 a[APPLICATION LEVEL<br/>ventilator control] --> p; 
 p[PLATFORM SPECIFICATION<br/>task scheduling management, device control] --> h[HARDWARE ABSTRACTION LAYER<br/>registers control, timers, GPIO, hardware bus];
 h --> H[HARDWARE<br/>Nucleo-64 STM32F401re]
  
```

# Current BOM
- [Electrical](https://docs.google.com/spreadsheets/d/1_NvC6ViJ7fQKQwTuPKZkGQVCNKL5TAbzBl8nPFkELWU/edit#gid=1128226664)
- [Pump: Mechanical and Pneumatic](https://docs.google.com/document/d/1n8rWsTMljOVRLjksvKj8XYxjAm04N5DOk_DLWTf8rpo/edit)

# Requirements 
- SRS: [Software Requirement Specification](https://docs.google.com/document/d/1lquzhkFKVn2kB4XRX_IB6UjnmzEWxNthVZpHbjmXzyY/edit)
- SLS: [System Level Specification](https://docs.google.com/document/d/1uNBJZNlGRI7032OVT9xqqrivNTxKk5M3to_6dL50T4c/edit) 
- Software Development Process: [SDP](https://drive.google.com/file/d/1fsL7-53iY86djGvn5w6K2igmh-bfr4xx/view?usp=sharing)
- Platform Architecture: [PA](https://drive.google.com/drive/u/1/folders/1-gNr6tptQKo_guWrqQ7_231LNLY7SveQ)

# MIRO Board for Collaborative Diagrams and Brainstorming
https://miro.com/app/board/o9J_ks7EbeI=/
- contains Software Development Process diagram (SDP)
- contains micro-controller / hardware diagram
- contains clinician-interface rough design