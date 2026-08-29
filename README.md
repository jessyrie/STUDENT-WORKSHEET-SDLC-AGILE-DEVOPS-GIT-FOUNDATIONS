STUDENT WORKSHEET: SDLC, AGILE, DEVOPS &
GIT FOUNDATIONS
Course Code / Subject:  SOFTWARE ENGINEERING 
Student Name:  JESSYRIE D. PEROL
Date: AUGUST 29, 2026                             Section:  3.5 - BSIT
GitHub Repository URL: 
https://github.com/jessyrie/STUDENT-WORKSHEET-SDLC-AGILE-DEVOPS-GIT-FOUNDATIONS/edit/main/README.md

PART 1: GITHUB ONBOARDING & SETUP
VERIFICATION
Part 1: GitHub Account Creation & Onboarding
Objective: Set up a centralized remote repository environment for future CI/CD and GitFlow
collaboration.
1. 	Account Registration
○	Go to github.com and click Sign Up.
○	Enter your academic email address, create a strong password, and select a 
	professional username (e.g., j-perminola).
○	Complete the verification puzzle and enter the launch code sent to your email.
2. 	Profile & Security Setup
○	Set your display name to your full name and upload a profile picture.
○	Go to Settings > Password and authentication and enable Two-Factor 
	Authentication (2FA) using an authenticator app or SMS.
3. 	Verification Task
○	Click the + icon in the top right and select New repository.
○	Name the repository sdlc-foundations-lab, set visibility to Public, check 
	Add a README file, and click Create repository.
○	Copy your public repository URL to submit alongside Part 2.
Task Checklist
●	[ ] Created GitHub account using academic email.
●	[ ] Enabled Two-Factor Authentication (2FA) in Settings.
●	[ ] Created public repository named sdlc-foundations-lab with a README.md.
●	[ ] Pasted public repository link in the header above.

PART 2: REAL-WORLD ENGINEERING SCENARIOS
Scenario A: SDLC & Framework Selection
Context: A fintech company wants to release a new peer-to-peer payment feature. A 
government regulatory agency requires complete compliance auditing before release, but 
competitors are rapidly capturing market share.
Task:
1. 	Compare Waterfall vs. Agile (Scrum) for this launch using the criteria below:
○	Adaptability & Time-to-Market
○	Regulatory & Compliance Risk Handling
2. 	Choose a hybrid or primary framework (e.g., Scrum vs. Waterfall vs. Spiral). Explain your 
	reasoning in 2–3 sentences.
Framework Comparison Table
Criteria
Waterfall
Agile (Scrum)

Adaptability
      &  

Time-to-Market
 Low — plan is fixed, hard to change once started
 Slow — one big release at the end
 High — easy to adjust anytime
 Fast — small releases every few weeks

Regulatory
      & 
Compliance Risk 
Handling
 Better — clear, structured, easy to audit
Better — clear, structured, easy to audit

 Harder — needs extra work to track changes
Higher risk — gaps possible without discipline


2. Framework Recommendation & Justification:
Which primary or hybrid framework (e.g., Scrum, Waterfall, or Spiral) do you recommend for this
fintech regulatory project? Explain your choice in 2–3 sentences.
Answer: 
I recommend a hybrid Scrum-Waterfall framework. Waterfall provides the structured documentation and fixed requirements needed for full regulatory compliance audits, while Scrum enables fast, iterative development to beat competitors to market. This hybrid model satisfies both strict compliance requirements and the need for a rapid release.



Scenario B: DevOps & CI/CD Pipeline Breakdown
Context: A team merges code, but the production app breaks during deployment because 
testing was done manually on individual laptops rather than in an automated pipeline.
Task: 
	1. 	Identify where the communication and process gap occurred between Dev and Ops.
2. 	Map out the automated CI/CD pipeline stages (Plan -> Code -> Build -> Test ->
Release -> Deploy ->Operate -> Monitor) and state which stage would catch this bug 
before it reaches production.






Stage
What Happens 
Bug Caught Here?

Plan
Requirements & design are define
No - planning only

Code
Developers write and merge code
No -  code only

Build
Code is compiled into a working app
 No - only checks that it compiles 

Test
Automated tests run automatically
Bugs found instantly 
 Yes, here
Automated testing catches the bug before release 

Release 
Approve version gets packaged
No - Only if test passed 

  Deploy
 App is sent to production 
No - assumes everything before it went fine

Operate
App is live and running 
Too late - bug is now affecting real users

Monitor 
Performance & errors are tracked 
 Too late - this reveals the damage after the fact 

















1. Gap Analysis: 
Identify where the communication and process breakdown occurred between Dev and Ops.
Answer: 

The problem happened because developers only tested the code on their own laptops by hand, instead of using a shared, automatic testing system. Ops had no way to check if the code actually worked before it went live, so code that was never properly tested got sent straight to production. The real gap: there was no required check between "code is done" and "code goes live.
2. Pipeline Stage Identification: 
Fill in the missing stages of the continuous assembly line and circle/bold the stage that catches 
local testing bugs before production release:
Plan -> Code -> Build -> Test -> Release -> Deploy -> Operate -> Monitor

Scenario C: Git Lifecycle & Branching Strategy
1. Data Movement Command Mapping
Write the standard Git command used to transfer code between each environment:
●	Working Directory -> Staging Area: git add
●	Staging Area -> Local Repository: git commit
●	Local Repository -> Remote Repository (GitHub): git push
●	Remote Repository -> Working Directory: git pull
2. GitFlow Collision Prevention:
Explain how utilizing Feature Branches and a Develop branch prevents two developers from 
overwriting each other's code on Main. ( 2 to 3 sentences)
Answer: 
Each developer works on their own separate branch, so they're not editing the same code at the same time. Before anything reaches Main, it first goes into the Develop branch, where everyone's changes are combined and checked together. This way, Main only gets clean, already-checked code — nobody accidentally overwrites someone else's work.


FINAL SUBMISSION CHECKLIST
●	[ ] Part 1 checklist completely verified.
●	[ ] All scenario questions answered clearly.
●	[ ] Repository set to Public for grading access.
