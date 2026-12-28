<img width="804" height="422" alt="image" src="https://github.com/user-attachments/assets/b57b7662-90b2-45fe-9356-db717102a72b" />

# SprayCheck
 
A "check before you spray" label checker for farmers. Built for the Patram Innovision Hackathon by BharatGen, Track 1: Paperwork on autopilot. Demo and testing focus on cotton.
 
## Problem
A farmer may use a product that is expired or not meant for their crop or pest. SprayCheck reads the printed label and flags these cases.
 
## Solution
The user uploads a label photo and gives their crop and target pest. Patram 1.5 reads the label, and fixed rules give a verdict with a reason. Missing or unclear information is sent to a person, and values are never guessed.
 
## Users
Cotton farmers and agri-input shopkeepers.
 
## Workflow
![SprayCheck workflow](workflow.png)
 
| Step | Type | Role |
|---|---|---|
| Document 1 | Your file | Uploads the label image |
| Parse 1 | Parse | Reads the document content |
| Kind 1 | Classify | Identifies the document type |
| Fields 1 | Extract | Extracts the label fields |
| Checks 1 | Check | Checks the extracted fields |
| Decision | Code decides | Gives the final verdict |
| Review 1 | Review | Human review |
| SprayCheck Result | Chat | Shows the result |
 
## Fields
Product name, approved crop, target pest, dosage, expiry date, batch number.
 
## Example output format
Illustrative only, not a test result.
 
```
Verdict: Do not use
Reason: Expiry date has passed
```
 
## Decision rules (in order)
1. Expiry date readable and passed: **Do not use**
2. Crop or pest readable and does not match: **Do not use**
3. Required field missing or unclear: **Ask an expert**
4. Otherwise: **Label matches**
 
## How to run
1. Open the workflow in BharatGen Playground.
2. Upload a label image.
3. Provide the crop and target pest.
4. Read the verdict and its reason.
 
## Testing
Use fictional labels only (at least 15; planned 20).
 
| Case | Count | Expected verdict |
|---|---|---|
| Valid | 4 | Label matches |
| Expired | 4 | Do not use |
| Wrong crop | 3 | Do not use |
| Wrong pest | 3 | Do not use |
| Missing field | 3 | Ask an expert |
| Blurred | 3 | Ask an expert |
 
The missing and blurred cases assume no readable expiry, crop or pest problem.
 
**Metrics**
- Field accuracy: correct fields / total fields
- Decision accuracy: correct verdicts / total labels
- Wrong pass: a bad or unclear label marked "Label matches"
 
**Baseline:** a plain "read this label and tell me if I can use it" prompt on the same images, with the same crop, pest and date.
 
 
| Measure | Result |
|---|---|
| Labels tested | _to fill_ |
| Field accuracy | _to fill_ |
| Decision accuracy | _to fill_ |
| Bad labels wrongly passed | _to fill_ |
| Baseline (plain prompt) | _to fill_ |
 
## Failures
_To fill after testing._
 
## Data and safety
No real Aadhaar, PAN, bank or medical records are used. Test labels and brands are fictional. Always follow the official label and local agricultural advice.
 
## Submission checklist
- [ ] Video (max 3 minutes)
- [ ] Write-up (max 2 pages)
- [ ] Workflow file
- [ ] At least 15 test cases with results
 
## Limitations
- "Label matches" does not mean the product is genuine or safe.
- It does not detect counterfeits or replace the QR check or an agriculture officer.
- Crops other than cotton are untested.
- Designed for English and mixed-English labels; regional languages are untested.
 
## Next steps
Test with real users, add more crops and local languages.
 
