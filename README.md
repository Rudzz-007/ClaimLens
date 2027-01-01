# ClaimLens

ClaimLens is a Web Application Development (WAD) project for vehicle insurance claims. The goal is to help customers submit accident photos and repair bills, track their claims, and understand the final decision. Insurance officers will review the evidence alongside model estimates and make the final decision.

**Current status — Registration prototype.** The customer registration form runs in a browser. It checks the inputs locally and displays a demo message. It does not create accounts or save personal information.

## Run the demo

1. Open [registration.html](./registration.html) in a browser. No installation or server is required.
2. Enter a sample name, email address, 10-digit phone number and matching passwords. Use fictional details.
3. Select **Register** to see the demo confirmation.

To test validation, try leaving a field blank, entering a nine-digit phone number or using two different passwords.

## Planned website structure

| User | Pages | Main tasks |
| --- | --- | --- |
| Customer | Registration, sign-in, dashboard, vehicles and policies | Manage vehicle details and view coverage |
| Customer | New claim, claim history, claim details | Upload evidence, track progress and download the decision letter |
| Insurance officer | Assigned claims, document review, AI assessment, decision | Compare evidence, request more information and record a decision |
| Administrator | Analytics, users, policies, assignments, activity log | Manage access, assign cases and monitor progress |

## How a claim will move through the system

1. A customer selects a vehicle and policy, describes the accident and uploads photos and a repair quotation.
2. The system checks the submission and prepares an assessment for the assigned officer.
3. The officer compares the assessment with the evidence and can request more documents or a physical inspection.
4. The officer records a decision and the reason. The customer can then view the outcome in the claim history.

## Planned machine learning models

| Task | Proposed model | What the officer will see |
| --- | --- | --- |
| Detect visible damage | YOLOv8 | Photos with boxes around damage such as dents and scratches |
| Estimate repair costs | XGBoost regressor | An estimated repair cost alongside the garage quotation |
| Flag claims for review | Random forest classifier | A risk score based on claim details and available history |

A photo may miss hidden damage. A gap between the estimated cost and the quotation is a reason to ask questions, not proof of fraud. No model will automatically reject a claim.

Training data still needs to be selected and validated. Repair cost estimates in particular will require relevant parts and labour prices. Any synthetic data used for the academic demo will be labelled.

## Technology stack

| Component | Technology | Status |
| --- | --- | --- |
| Registration form | HTML, CSS, JavaScript | Implemented |
| Web application | React | Planned |
| REST API | Python, FastAPI | Planned |
| Database | Neon PostgreSQL, SQLAlchemy | Planned |
| Machine learning | YOLOv8, XGBoost, scikit-learn | Planned |

## Development roadmap

- [x] Build the registration form and browser-side validation.
- [ ] Connect registration and sign-in to FastAPI and PostgreSQL.
- [ ] Add role-based access for customers, officers and administrators.
- [ ] Build claim submission, private file uploads and status tracking.
- [ ] Implement officer review and decision history.
- [ ] Train and evaluate the three models before integrating them into the review page.
