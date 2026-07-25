# az104-ngo-carevillage-stack
Hands-on AZ-104 study project, building Azure infrastructure for a simulated South African NGO with multi-funder compliance  documented from beginner to exam day.
👋 Where I'm Starting From
I'm being upfront about this because cuase rather than you'll know exactly what they're looking at:

4+ years of IT experience across service desk support, Microsoft 365 administration, and IT asset management.
Certified: AZ-900.
Currently studying for AZ-104 this repo is my study project, not a finished portfolio piece.
Goal: move from IT support into a junior Cloud Administrator / Cloud Engineer role in South Africa.

I'm not presenting this as expert-level work. I'm presenting it as evidence of how I approach an unfamiliar problem, read the actual exam objectives, map them onto a real business case, and build it step by step, in public, with my reasoning documented at every stage. 

🏢 The Business Case
Carevillage (a fictional composite NGO) has its head office in Johannesburg, which runs everything centrally finance, HR, donor compliance, and IT. Branch offices are field/program sites across Mpumalanga (Middelburg, eMalahleni, Ermelo) and Limpopo (Siyabuswa, Vaalwater, Sekhukhune, Mopani, Vhembe), with a 9th branch planned for Khayelitsha, Cape Town. No branch has a dedicated onsite IT technician every branch is supported entirely remotely.

Funding comes from three sources being government grants, corporate donations, and individual donors each with different compliance terms and audit rights. 

The problems this build solves:

Manual, spreadsheet-based receipt and invoice tracking with no audit trail
No centralized control over who can access what, including sensitive beneficiary data
Constant outages (load shedding + flaky branch ISPs) with no fast way to tell what caused them
No provable POPIA/compliance posture for funders who require it
The hardest one: money from government, corporate, and individual donors has to be tracked, reported, and audited separately — one funder's data can never be commingled with another's
