Credit Management and Collections

Credit Limit Allocation

Requirement Overview

The client requires the system to maintain customer credit information, including credit limits, credit status, and credit application details. The system should evaluate customer exposure during the rental lifecycle and prevent or control transactions when customer credit risk exceeds defined thresholds.

The requirement specifically mentions exposure calculation using:

Open Accounts Receivable (AR)

Unbilled Rental Value

New Order Value

The system should either block transactions or route them for approval when credit limits are exceeded or invoices become overdue.



Our Understanding

This requirement is not primarily about storing a credit limit.

The actual business objective is to protect the rental company from financial risk.

In a rental business, equipment is often dispatched before payment is received. This creates financial exposure for the rental company. The client wants the system to continuously assess this exposure and prevent additional business from being transacted when the customer becomes a credit risk.

The capability acts as a financial gatekeeper across the rental lifecycle and influences whether a customer can:

Receive a quote

Create a reservation

Create an agreement

Continue renting equipment

This requirement effectively introduces credit governance into the platform.



Requirement Breakdown

Credit Profile Management

Maintain:

Credit Limit

Credit Status

Credit Application Details

Credit Approval Information



Credit Status Management

Statuses currently identified:

Approved

COD (Cash on Delivery)

Hold

Additional statuses may emerge during discovery.



Exposure Calculation

Exposure calculation currently includes:

Open AR

Unbilled Rental Value

New Order Value

Total Exposure = Open AR + Unbilled Rental + New Order Value



Credit Validation

Credit checks should occur during:

Quote Creation

Reservation Creation

Agreement Creation



Credit Decisioning

When exposure exceeds limits:

Block Transaction OR

Route for Approval



Collections Control

Past due invoices should impact future transactions.



Information Missing / Requirement Gaps

Gap 1: Credit Limit Ownership

The requirement does not specify:

Is credit limit maintained at customer level?

Parent customer level?

Branch level?

Corporate account level?

This significantly impacts design.



Gap 2: Credit Status Lifecycle

Only three statuses are mentioned:

Approved

COD

Hold

The process for moving between these statuses is not defined.

Questions that remain unanswered:

Who places a customer on Hold?

Who removes Hold?

Is approval workflow required?

Is status change audited?



Gap 3: Exposure Calculation Logic

The formula is provided, but calculation rules are not.

Examples:

How is unbilled rental calculated?

Are taxes included?

Are pending invoices included?

Are reservations included before agreement creation?

Business rules are missing.



Gap 4: Approval Workflow

The requirement states:

block or route for approval

However, approval routing is undefined.

Missing information:

Who approves?

Based on what thresholds?

Single-level approval?

Multi-level approval?



Gap 5: Collections Integration

Past due invoices are referenced but not defined.

Missing information:

How many days overdue trigger restriction?

Does every overdue invoice trigger a block?

Are warning thresholds required?



Product & Screen Implications

Based on current understanding, a dedicated Credit Management section may be required.

Potential fields:

Field

Purpose

Credit Limit

Maximum approved exposure

Credit Status

Approved / COD / Hold

Credit Available

Remaining usable credit

Current Exposure

Total exposure calculation

Open AR

Outstanding receivables

Unbilled Rental Value

Active rental exposure

Credit Application Number

Reference to approval process

Approval Date

Credit approval date

Approved By

Credit approver

Hold Reason

Reason for restriction

Additional workflow and approval fields may emerge after discovery.



Key Business Decisions Required

Decision 1

What is the source of truth for customer credit limits?

Customer

Parent Customer

Corporate Account



Decision 2

What is the exact exposure calculation methodology?

The formula is provided, but calculation rules are not.



Decision 3

Should the system:

Hard Stop transactions

Soft Warning

Approval Workflow

when limits are exceeded?



Decision 4

Who can approve credit exceptions?

Branch Manager

Finance Team

Credit Team

Regional Manager



Decision 5

What overdue criteria should trigger restrictions?

Examples:

Any overdue invoice

30 Days Past Due

60 Days Past Due

Business policy required.



Product Risks & Ambiguities

Risk 1: Undefined Approval Matrix

Approval routing is mentioned but approval hierarchy is not defined.

This could significantly impact workflow design.



Risk 2: Exposure Calculation Variations

Different rental businesses calculate exposure differently.

A clear formula is required before development begins.



Risk 3: Customer Hierarchy Complexity

Large customers may operate under multiple branches or sites.

Credit may be shared or isolated.

Current requirement does not define this behavior.



BRD Build Inputs

This requirement will likely generate dedicated BRD sections for:

Credit Profile Management

Credit Application Process

Credit Status Management

Exposure Calculation Logic

Credit Validation Rules

Credit Approval Workflow

Collections Integration

Exception Management



Discovery Conclusion

The current requirement clearly establishes the need for customer credit management and exposure-based transaction control. However, the requirement is presently focused on business intent rather than implementation detail.

The most critical discovery areas are:

Exposure calculation methodology.

Credit approval workflow.

Customer credit hierarchy structure.

Overdue invoice handling rules.

Transaction blocking vs approval routing behavior.

Until these decisions are clarified, the requirement describes the desired business outcome but does not yet provide enough information to fully design the product capability.







Insurance & LDW

Rental Insurance Master

Requirement Overview

The client requires the system to maintain customer insurance information and validate insurance coverage during rental agreement creation. The solution should store Certificate of Insurance (COI) details including policy information, coverage details, limits, effective dates, expiry dates, and additional insured information.

If valid insurance is unavailable, expired, or does not meet business requirements, the system should either:

Apply LDW (Loss Damage Waiver)

Block the agreement

Trigger approval/workflow actions based on company policy

The system should also proactively track policy expiry and generate alerts.



Our Understanding

This requirement is not simply about storing insurance certificates.

The actual business objective is to determine who carries the risk when rental equipment is damaged, lost, stolen, or involved in an incident during the rental period.

From a rental business perspective, every agreement must answer a fundamental question:

"Is the customer's insurance protecting the rental company, or does the rental company need to provide protection through LDW?"

This capability therefore becomes a risk management and liability control function rather than merely a customer master data function.

The Insurance Master serves as the decision-making foundation for:

Agreement Creation

LDW Application

Risk Assessment

Customer Compliance

Billing

Unlike Credit Management, which manages financial risk, this requirement manages asset and liability risk.



Requirement Breakdown

Insurance Profile Management

The system should maintain:

Insurance Carrier

Policy Number

Coverage Types

Coverage Limits

Effective Date

Expiry Date

Additional Insured Information

This becomes the customer's insurance record.



Certificate of Insurance (COI) Validation

During agreement creation, the system should validate:

Insurance exists

Insurance is active

Insurance has not expired

Coverage meets business requirements

Only validated insurance should be considered acceptable.



Insurance Decision Framework

Agreement creation should evaluate:

Valid Insurance Available

Customer insurance is accepted.

LDW may not be required.



Insurance Missing

Customer has not provided insurance.

Business policy determines whether:

LDW is applied

Agreement is blocked



Insurance Expired

Customer insurance is no longer valid.

Business policy determines whether:

LDW is applied

Agreement is blocked

Approval is required



LDW Triggering

Insurance validation directly influences LDW behavior.

The requirement implies:

Valid Insurance

↓

No LDW Required

Invalid / Missing Insurance

↓

Apply LDW OR Block Agreement



Expiry Monitoring

The system should monitor upcoming insurance expirations and generate alerts before policies expire.

This prevents customers from unknowingly renting equipment with invalid coverage.



Information Missing / Requirement Gaps

Gap 1: Insurance Acceptance Criteria

The requirement lists insurance attributes but does not define what constitutes valid insurance.

Examples:

Minimum coverage amount?

Required coverage types?

Branch-specific requirements?

Equipment-specific requirements?

The business acceptance criteria are currently undefined.



Gap 2: Coverage Validation Rules

The requirement states coverage types and limits should be stored.

However, the validation logic is unclear.

Questions requiring clarification:

Is general liability sufficient?

Is equipment coverage mandatory?

Are different coverages required for different equipment classes?

This directly impacts agreement validation.



Gap 3: LDW Decision Logic

The requirement states:

apply LDW or block per policy

The actual business policy is not defined.

Missing information:

When should LDW be automatically applied?

When should agreement creation be blocked?

Are approvals allowed?



Gap 4: Multiple Insurance Policies

The requirement assumes a single policy structure.

However many enterprise customers maintain multiple policies.

Examples:

General Liability

Equipment Insurance

Umbrella Coverage

The requirement does not define how multiple policies should be handled.



Gap 5: Insurance Expiry Workflow

Expiry alerts are mentioned, but actions are not defined.

Questions requiring clarification:

Who receives alerts?

Customer?

Sales?

Credit Team?

Operations?

The operational workflow is unclear.



Gap 6: Agreement Impact

The requirement validates insurance during agreement creation.

However it does not define what happens when:

Insurance expires during an active rental.

Insurance is replaced during a rental.

Coverage limits change.

These are common business scenarios.



Product & Screen Implications

Based on current understanding, a dedicated Insurance section may be required.

Insurance Information

Field

Purpose

Insurance Carrier

Insurance provider

Policy Number

Policy identifier

Coverage Type

Insurance classification

Coverage Limit

Approved coverage amount

Effective Date

Policy start date

Expiry Date

Policy expiration

Additional Insured

Rental company protection

Policy Status

Active / Expired / Pending



Validation Information

Field

Purpose

Insurance Validation Status

Pass / Fail

Validation Date

Latest validation

Validated By

User or process

Expiry Warning Status

Alert tracking



LDW Information

Field

Purpose

LDW Required

Yes / No

LDW Reason

Missing/Expired Insurance

Override Status

Approval tracking



Key Business Decisions Required

Decision 1

What insurance requirements must be satisfied before an agreement can be created?

A clear compliance checklist is required.



Decision 2

Under what circumstances should LDW automatically replace customer insurance?

The business policy is currently undefined.



Decision 3

When should the system block agreement creation instead of applying LDW?

This is a major operational decision.



Decision 4

Should different equipment categories require different insurance coverage levels?

For example:

Generator

Excavator

Aerial Lift

may have different risk profiles.



Decision 5

What should happen if insurance expires during an active rental agreement?

This is a critical lifecycle decision.



Decision 6

Who owns insurance approval and validation?

Possible owners:

Sales

Operations

Risk Team

Finance

Ownership is currently undefined.



Product Risks & Ambiguities

Risk 1: Undefined Insurance Compliance Rules

Without clear acceptance criteria, insurance validation becomes subjective.



Risk 2: LDW vs Insurance Conflict

The requirement references both customer insurance and LDW but does not define the decision hierarchy between them.



Risk 3: Active Agreement Exposure

Insurance may expire while equipment remains on rent.

The requirement does not currently define how this scenario is managed.



Risk 4: Multiple Policy Management

Enterprise customers often maintain multiple policies and coverage structures.

The current requirement does not define how these scenarios should be supported.



BRD Build Inputs

This requirement will likely generate dedicated BRD sections for:

Rental Insurance Master

Insurance Profile Management

Certificate of Insurance (COI) Management

Insurance Validation Rules

Coverage Compliance Rules

LDW Decision Logic

Insurance Expiry Monitoring

Insurance Alert Management

Agreement Validation Rules

Insurance Exception Handling



Discovery Conclusion

The Rental Insurance Master is not simply a repository for insurance documents. It acts as the primary risk assessment mechanism that determines whether customer insurance adequately protects the rental company and whether LDW should be applied.

The most critical discovery areas are:

Insurance acceptance criteria.

Coverage validation rules.

LDW application policy.

Agreement blocking rules.

Insurance expiry handling.

Multi-policy customer scenarios.

Insurance ownership and approval process.

Until these decisions are clarified, the requirement establishes the business intent but does not fully define how insurance compliance and LDW determination should operate within the rental platform.





Insurance & LDW

LDW Calculations – When Insurance is Not Available

Requirement Overview

The client requires the system to automatically calculate and apply Loss Damage Waiver (LDW) charges when a customer does not have valid insurance coverage. The LDW charge is typically calculated as a percentage of rental revenue and may vary based on equipment category, equipment class, or branch.

The requirement further specifies that LDW:

Can be configured by Cat/Class/Branch

May have taxability rules

May have deductible rules

Is automatically applied to agreements

Is recalculated during each billing cycle

Can only be waived through an authorized process



Our Understanding

This requirement is not primarily about a charge calculation.

The actual business objective is to provide a controlled risk-transfer mechanism when customer insurance is unavailable or insufficient.

From a rental business perspective, once customer insurance validation fails, the business has two choices:

Reject Rental

OR

Transfer Risk Through LDW

The client appears to be choosing the second option for many scenarios.

LDW therefore becomes a commercial and risk-management product rather than simply an additional charge.

Unlike Misc Charges, which recover operational costs, LDW exists specifically to reduce the rental company's financial exposure in the event of:

Equipment Damage

Equipment Loss

Theft

Certain Covered Incidents

The requirement suggests that LDW is tightly integrated with:

Insurance Validation

Agreement Creation

Billing

Invoicing

and should continue throughout the rental lifecycle.



Requirement Breakdown

Insurance Validation Trigger

LDW should be evaluated when:

Insurance is missing

Insurance is expired

Insurance fails validation

The Insurance Master becomes the trigger point for LDW determination.



LDW Calculation Engine

The requirement indicates that LDW is calculated as:

Percentage of Rental Revenue

Example:

Rental Value = $10,000

LDW Rate = 10%

LDW Charge = $1,000

The actual calculation methodology still requires clarification.



LDW Configuration

LDW rates may vary based on:

Equipment Category

Example:

Earthmoving Equipment

Generators

Access Equipment

Different categories may carry different risk profiles.



Equipment Class

More granular pricing control.



Branch

Individual branches may operate under different commercial policies.



Billing Integration

LDW is not a one-time setup value.

The requirement explicitly states:

Recalculated each billing cycle

This means LDW must participate in recurring billing calculations.



Deductible Management

The requirement references deductible rules.

This suggests the business may need to track:

Customer deductible amount

LDW coverage limits

Damage responsibility thresholds

However the actual business rules are not yet defined.



Tax Treatment

The requirement references taxability.

This indicates LDW may:

Be taxable

Be non-taxable

depending on jurisdiction or business rules.



LDW Waiver Process

The requirement explicitly states:

Waivable only with permission

This introduces approval and governance requirements.



Information Missing / Requirement Gaps

Gap 1: LDW Calculation Methodology

The requirement states:

Typically a % of rental

However calculation rules are not defined.

Missing information:

Percentage source

Fixed vs variable rates

Equipment-specific percentages

Customer-specific percentages

This is the most critical gap.



Gap 2: LDW Configuration Hierarchy

The requirement mentions:

Cat/Class

Branch

However precedence rules are not defined.

Example:

If:

Category Rate = 8%

Class Rate = 10%

Branch Rate = 12%

Which value wins?

A hierarchy must be defined.



Gap 3: Waiver Approval Process

The requirement states LDW may be waived.

Missing information:

Who can waive?

Sales?

Branch Manager?

Finance?

Risk Team?

This directly impacts workflow design.



Gap 4: Insurance Exception Handling

The requirement assumes invalid insurance results in LDW.

However business rules are unclear when:

Insurance partially meets requirements

Insurance expires during rental

Insurance is updated after agreement creation

These are common scenarios.



Gap 5: Deductible Rules

Deductibles are mentioned but not defined.

Business clarification required:

How deductibles are determined

Whether deductibles vary by equipment

Whether deductibles appear on agreements



Gap 6: Billing Recalculation Logic

The requirement states LDW is recalculated every billing cycle.

However it does not define:

What triggers recalculation

Whether prior invoices are adjusted

How agreement amendments affect LDW



Product & Screen Implications

Based on current understanding, LDW may require dedicated configuration and agreement sections.

LDW Configuration

Field

Purpose

LDW Code

Unique identifier

LDW Percentage

Charge percentage

Equipment Category

Rate applicability

Equipment Class

Rate applicability

Branch

Rate applicability

Effective Date

Activation date

Status

Active/Inactive



Agreement-Level LDW

Field

Purpose

LDW Applied

Yes / No

LDW Reason

Insurance exception reason

LDW Rate

Applied percentage

LDW Amount

Calculated charge

Waiver Status

Applied / Waived

Waiver Reason

Exception justification

Approved By

Waiver authority



Key Business Decisions Required

Decision 1

What is the exact LDW calculation methodology?

The requirement currently provides only a high-level calculation approach.



Decision 2

What hierarchy should determine the final LDW rate?

Possible levels:

Category

Class

Branch

Customer



Decision 3

Under what conditions should LDW automatically apply?

The current trigger conditions are not fully defined.



Decision 4

Who can authorize LDW waivers?

This is a major control requirement.



Decision 5

How should LDW behave when insurance becomes available after agreement creation?

Business policy is required.



Decision 6

How should deductible rules be managed and presented?

The requirement references deductibles but provides no operational guidance.



Product Risks & Ambiguities

Risk 1: Undefined LDW Hierarchy

Multiple configuration levels are referenced, but prioritization rules are absent.

This may create inconsistent calculations.



Risk 2: Waiver Governance

LDW directly impacts revenue and risk exposure.

An undefined waiver process may create compliance and revenue leakage issues.



Risk 3: Billing Dependency

Because LDW is recalculated every billing cycle, its behavior is heavily dependent on the billing engine.

Any ambiguity here will impact invoicing.



Risk 4: Insurance-LDW Relationship

The interaction between Insurance Validation and LDW Application is only partially defined.

A clear decision framework is required.



BRD Build Inputs

This requirement will likely generate dedicated BRD sections for:

LDW Configuration Management

LDW Rate Determination

Insurance Validation Integration

LDW Calculation Rules

Taxability Rules

Deductible Rules

Agreement-Level LDW Processing

Recurring LDW Billing

LDW Waiver Workflow

LDW Exception Management



Discovery Conclusion

The LDW capability is not merely a charge calculation engine. It is the mechanism through which the rental company manages asset risk when valid customer insurance is unavailable.

The most critical discovery areas are:

LDW calculation methodology.

Configuration hierarchy (Category/Class/Branch).

Insurance-to-LDW decision rules.

Waiver approval process.

Deductible management.

Billing cycle recalculation behavior.

Tax treatment of LDW charges.

Until these decisions are clarified, the requirement establishes the business objective but does not fully define how LDW should operate operationally, financially, and contractually within the rental platform.



Misc Charges

Misc Charges Application on Quote / Reservation / Agreement

Requirement Overview

The client requires the ability to apply miscellaneous charges throughout the rental lifecycle. These charges should be available during Quote, Reservation, and Agreement creation and should flow through the transaction lifecycle until invoicing.

The requirement also specifies that charges may be billed either as:

One-Time Charges

Recurring Charges

and should ultimately appear on customer invoices.



Our Understanding

This requirement is not simply about adding extra charges.

The actual business objective is to allow the rental company to recover costs that are not covered by standard equipment rental rates.

In rental businesses, many customer charges exist outside the core rental rate, such as:

Delivery Charges

Pickup Charges

Environmental Fees

Cleaning Charges

Fuel Charges

Administrative Fees

Documentation Charges

Damage Protection Fees

Site Service Charges

The client wants these charges to be configurable and consistently carried throughout the rental transaction lifecycle without requiring users to manually re-enter them at every stage.

The key expectation appears to be:

"A charge applied once should follow the transaction until invoicing."



Requirement Breakdown

Misc Charge Selection

Users should be able to select predefined miscellaneous charges.

Examples:

Delivery Fee

Pickup Fee

Cleaning Fee

Environmental Fee



Charge Application

Charges can be applied at:

Quote

Reservation

Agreement



Charge Inheritance

Charges should flow through:

Quote

 ↓

Reservation

 ↓

Agreement

 ↓

Invoice

without requiring re-entry.



Charge Type

Two billing methods are identified:

One-Time Charges

Charged once during the rental lifecycle.

Examples:

Delivery Fee

Setup Fee

Documentation Fee



Recurring Charges

Charged repeatedly based on billing cycle.

Examples:

Site Service Fee

Maintenance Fee

Monitoring Fee



Invoice Integration

Charges should ultimately appear on customer invoices.



Information Missing / Requirement Gaps

Gap 1: Misc Charge Ownership

The requirement does not specify where charges originate.

Possible options:

Misc Charge Master

Customer Specific Charges

Agreement Specific Charges

Branch Specific Charges

This impacts setup and maintenance.



Gap 2: Supported Charge Types

The requirement says "Misc Charges" but does not define what charges the client intends to support.

We need clarity on:

Delivery

Pickup

Fuel

Cleaning

Environmental

Administrative

or any other business-specific charges.



Gap 3: Inheritance Rules

The requirement states charges flow through the lifecycle.

However, behavior is unclear when:

Quote is revised

Reservation is modified

Agreement is amended

We need to understand how changes propagate.



Gap 4: Recurring Charge Logic

Recurring charges are mentioned but billing behavior is undefined.

Questions requiring business clarification:

Every billing cycle?

Monthly only?

Configurable frequency?

Same billing schedule as rental?



Gap 5: Tax Treatment

The requirement does not define:

Taxable charges

Non-taxable charges

Tax calculation method

This may impact invoicing significantly.



Product & Screen Implications

Based on current understanding, users will likely need a dedicated Misc Charges section within transactional screens.

Potential fields:

Field

Purpose

Charge Code

Unique charge identifier

Charge Description

Charge name

Charge Type

One-Time / Recurring

Charge Amount

Fixed amount

Charge Calculation Method

Fixed / Percentage

Tax Applicable

Yes / No

Effective Date

Charge start date

Billing Frequency

If recurring

Notes

Additional comments

The final field set will depend on business clarification and master data design.



Key Business Decisions Required

Decision 1

What miscellaneous charges will be supported in MVP?

The business should provide a definitive charge catalogue.



Decision 2

Can users create ad-hoc charges or only select predefined charges?

This will significantly impact control and governance.



Decision 3

Can charges be modified after they have flowed from Quote to Reservation or Agreement?



Decision 4

How should recurring charges behave?

Should they follow the agreement billing cycle automatically?



Decision 5

Should charges be inherited automatically or can users remove/edit them during later stages?



Product Risks & Ambiguities

Risk 1: Undefined Charge Catalogue

Without a defined list of charges, product design becomes speculative.



Risk 2: Recurring Charge Complexity

Recurring charges may become tightly coupled with Billing Methods and Invoice Processing.

This creates dependency on other Sprint 2 capabilities.



Risk 3: Charge Inheritance Rules

Changes made at Reservation or Agreement level may create synchronization issues if inheritance behavior is not clearly defined.



BRD Build Inputs

This requirement will likely generate dedicated BRD sections for:

Misc Charge Master

Charge Application Process

Charge Inheritance Rules

One-Time Charge Processing

Recurring Charge Processing

Invoice Integration

Tax Treatment

Charge Modification Rules



Discovery Conclusion

The requirement clearly establishes the need for additional customer charges outside standard rental pricing and requires those charges to move seamlessly through the rental lifecycle.

The most important discovery areas are not the charges themselves, but:

What charge catalogue will be supported.

How charges are inherited between Quote, Reservation, and Agreement.

How recurring charges interact with billing cycles.

Whether users can create ad-hoc charges.

How taxes and invoice calculations should treat miscellaneous charges.

Once these decisions are clarified, the capability can be translated into master data design, transaction screens, invoice logic, and BRD requirements.



Personalization

List Screen Personalization

Requirement Overview

The client requires users to personalize list and grid-based screens throughout the application. Users should be able to control how information is displayed by configuring columns, sorting, filtering, grouping, and screen layouts.

Personalized views should be saved for future use and may optionally be shared with other users based on role or business function. This capability applies across operational screens such as Customers, Equipment, Quotes, Reservations, Agreements, Invoices, and other transaction lists. 

Our Understanding

This requirement is not simply about moving columns around on a screen.

The actual business objective is to allow different users to work with the same data in different ways without requiring system customization.

In a rental business, different departments consume the same information but focus on different attributes.

For example:

Operations Team

May care about:

Equipment Status

Job Site

Delivery Date

Return Date



Finance Team

May care about:

Invoice Status

Customer Balance

Billing Cycle

Credit Status



Branch Manager

May care about:

Revenue

Fleet Utilization

Open Agreements

Overdue Returns



Rather than creating multiple screens for each department, the system should allow users to configure views that match how they perform their daily work.

This is fundamentally a productivity and usability capability.



Requirement Breakdown

Column Personalization

Users should be able to:

Show Columns

Hide Columns

Reorder Columns

Example:

Agreement List

User A may want:

Agreement Number

Customer

Job Site

Status

User B may want:

Agreement Number

Invoice Status

Balance Due

Credit Status



Sorting

Users should be able to sort data by selected fields.

Examples:

Agreement Date

Customer Name

Return Date

Invoice Amount

This allows users to prioritize information based on operational needs.



Filtering

Users should be able to apply filters to reduce the visible dataset.

Examples:

Active Agreements

Overdue Returns

Open Invoices

Equipment On Rent

This becomes especially important when large volumes of records exist.



Grouping

The requirement specifically mentions grouping.

Examples:

Group Agreements By:

Branch

Customer

Status

Group Equipment By:

Category

Class

Availability Status

This improves operational visibility.



Saved Views

Users should be able to save personalized configurations.

Example:

My Active Agreements

or

Open Invoices - Bangalore

The saved configuration should persist across sessions.



Shared Views

The requirement introduces role-based sharing.

Examples:

Operations Team View

Finance Team View

Branch Manager View

This allows standardized views to be distributed across groups of users.



Information Missing / Requirement Gaps

Gap 1: Scope of Supported Screens

The requirement mentions list screens but does not define which screens support personalization.

Questions requiring clarification:

Customer List?

Equipment List?

Quotes?

Reservations?

Agreements?

Invoices?

This impacts implementation scope significantly.



Gap 2: Sharing Model

The requirement states:

optionally shared by role

However the sharing mechanism is not defined.

Questions include:

Role Sharing Only?

User Sharing?

Branch Sharing?

Company-Wide Sharing?



Gap 3: Default View Management

The requirement does not define:

System Default View

Personal Default View

Role Default View

Priority rules need clarification.



Gap 4: Filter Persistence Rules

The requirement does not specify whether:

Filters are temporary

Filters are saved automatically

Filters are saved only in named views

This impacts user experience.



Gap 5: Security Boundaries

The requirement allows sharing views.

However it does not define whether shared views can expose data that users would not normally have permission to access.

Security rules must be clearly defined.



Gap 6: Export Integration

Many list screens eventually support exports.

The requirement does not clarify whether personalized views influence:

Excel Exports

PDF Exports

Reports



Product & Screen Implications

Based on current understanding, each list screen may require personalization controls.

Display Configuration

Field

Purpose

Available Columns

Fields available for display

Visible Columns

User-selected columns

Column Order

Display sequence

Column Width

Layout preference



View Configuration

Field

Purpose

View Name

Saved view identifier

Default View

User default

Shared View

Shared visibility

View Owner

Creator



Data Controls

Field

Purpose

Sort Criteria

Data ordering

Filter Criteria

Data filtering

Group Criteria

Data grouping



Key Business Decisions Required

Decision 1

Which list screens support personalization?

The business should identify the MVP scope.



Decision 2

Can users create unlimited views or should limits apply?

This affects usability and administration.



Decision 3

Who can create shared views?

Possible options:

Any User

Managers

Administrators



Decision 4

What level of sharing should be supported?

User

Role

Branch

Organization



Decision 5

Should role-based default views automatically appear for new users?

This affects onboarding and consistency.



Decision 6

Should exports respect personalized views?

Many users expect exported data to match what they see on-screen.



Product Risks & Ambiguities

Risk 1: Inconsistent User Experience

If every user creates different layouts, support and training may become difficult.

Role-based standard views may be required.



Risk 2: Excessive Configuration Complexity

Too many personalization options may make screens harder to manage than the underlying business process.



Risk 3: Security Exposure

Shared views must respect underlying data permissions.

A shared view should never expose restricted information.



Risk 4: Performance Impact

Complex filters, groupings, and large datasets may impact screen performance if not properly designed.



BRD Build Inputs

This requirement will likely generate dedicated BRD sections for:

List Screen Personalization Framework

Column Management

Sorting Configuration

Filtering Configuration

Grouping Configuration

Saved Views

Shared Views

Default View Management

Personalization Security Rules

Personalization Export Behavior



Discovery Conclusion

List Screen Personalization is not simply a UI convenience feature. It is a productivity capability that allows different business functions to consume the same operational data in ways that support their specific responsibilities.

The most critical discovery areas are:

Screens included in personalization scope.

View sharing model.

Default view behavior.

Security and permission rules.

Saved view management.

Export integration.

Role-based personalization strategy.

Until these decisions are clarified, the requirement establishes the desired user experience but does not fully define how personalization should be governed, shared, and maintained across the rental platform.





Personalization

Detail Screen Personalization

Requirement Overview

The client requires administrators to configure detail and form screens without code changes. Administrators should be able to control how screens appear to different users by managing fields, sections, labels, and validation requirements.

The requirement specifically allows administrators to:

Show or Hide Fields

Reorder Fields

Show or Hide Sections

Reorder Sections

Rename Labels

Make Fields Mandatory

Configuration should be supported at:

User Level

Role Level

Company Level

This capability applies to transaction and master data screens such as Customers, Equipment, Quotes, Reservations, Agreements, Deliveries, Returns, and Invoices. [RentToRent...overy.xlsx | Excel], [Oct 9.txt | Txt]



Our Understanding

This requirement is not simply about changing screen layouts.

The actual business objective is to allow the application to adapt to different business processes without requiring software development.

Unlike List Personalization, which changes how users view data, Detail Screen Personalization changes how users capture and maintain data.

For example, a rental company may decide that:

One branch requires Insurance information.

Another branch does not.

One role must capture Job Site information.

Another role should not even see those fields.

One company requires Purchase Order numbers.

Another company makes them optional.

Instead of creating multiple versions of the same screen, administrators can configure screen behavior through metadata.

This capability effectively becomes a low-code configuration framework for the platform.



Requirement Breakdown

Field Visibility Management

Administrators should be able to control whether fields appear on screens.

Examples:

Agreement Screen

Visible Fields:

Customer

Job Site

PO Number

Billing Method

Hidden Fields:

Internal Cost Fields

Credit Exposure Fields

depending on user permissions and business requirements.



Section Visibility Management

The requirement references sections as configurable elements.

Examples:

Agreement Screen Sections:

Customer Information

Pricing Information

Billing Information

Insurance Information

Organizations may choose to hide sections that are not relevant to their processes.



Field Ordering

Administrators should be able to control the sequence of fields.

Example:

Current Layout

Customer

Agreement Date

Job Site

Modified Layout

Customer

Job Site

Agreement Date

to better match business workflows.



Section Ordering

Entire screen sections should be rearrangeable.

Example:

Some businesses may prefer:

Customer

↓

Equipment

↓

Pricing

while others may prioritize:

Customer

↓

Pricing

↓

Equipment



Label Customisation

The requirement explicitly allows label renaming.

Examples:

Customer

may become

Account

or

Client

depending on business terminology.

Similarly:

Agreement

may become

Contract

if required by the organization.



Mandatory Field Management

Administrators should be able to define whether fields are required.

Example:

PO Number

Company A:

Optional

Company B:

Mandatory

This allows the application to enforce company-specific business processes.



Configuration Scope

The requirement introduces three configuration levels.

User-Level Configuration

Specific users receive unique screen behavior.



Role-Level Configuration

Users sharing a role receive the same configuration.

Examples:

Sales Representative

Dispatcher

Branch Manager

Finance User



Company-Level Configuration

Entire organizations receive a common screen configuration.



Information Missing / Requirement Gaps

Gap 1: Configuration Hierarchy

The requirement supports:

User

Role

Company

However precedence rules are not defined.

Example:

If:

Company says Field = Hidden

Role says Field = Visible

User says Field = Hidden

Which configuration wins?

This is the most important gap in the requirement.



Gap 2: Supported Screens

The requirement references detail screens but does not define scope.

Questions include:

Customer Screen

Equipment Screen

Agreement Screen

Invoice Screen

Reservation Screen

The configuration framework scope needs clarification.



Gap 3: Label Translation Rules

The requirement supports label changes but does not define:

Single Language

Multi-Language

Role-Based Terminology

This may become important for enterprise deployments.



Gap 4: Mandatory Field Validation Behavior

The requirement does not define:

When validation occurs

Save Validation

Submit Validation

Workflow Validation

Business rules need clarification.



Gap 5: Section Dependencies

The requirement allows fields and sections to be hidden.

However behavior is unclear when:

Mandatory fields exist within hidden sections

Business rules reference hidden fields

Integrations require hidden data

These dependencies need definition.



Gap 6: Administration Ownership

The requirement does not specify who maintains configurations.

Potential owners:

System Administrator

Business Administrator

Branch Administrator

This impacts governance.



Product & Screen Implications

Based on current understanding, the platform may require a Screen Configuration Administration module.

Field Configuration

Field

Purpose

Screen Name

Configured screen

Field Name

Target field

Visible

Yes / No

Mandatory

Yes / No

Label Override

Custom label

Display Order

Position control



Section Configuration

Field

Purpose

Section Name

Configurable section

Visible

Yes / No

Display Order

Position control



Configuration Scope

Field

Purpose

Company

Company-specific setup

Role

Role-specific setup

User

User-specific setup

Effective Configuration

Final applied configuration



Key Business Decisions Required

Decision 1

What is the configuration hierarchy?

A precedence model must be defined.

Example:

User

↓

Role

↓

Company

or another hierarchy.



Decision 2

Which screens support personalization?

The business should define MVP scope.



Decision 3

Can administrators create entirely new sections or only configure existing ones?

This significantly impacts platform flexibility.



Decision 4

Should mandatory field rules be configurable by screen status?

Example:

Draft Agreement:

PO Optional

Active Agreement:

PO Mandatory



Decision 5

Who can manage screen configurations?

Governance ownership is required.



Decision 6

Should label changes be global or configuration-specific?

This affects consistency across the platform.



Product Risks & Ambiguities

Risk 1: Configuration Conflict

Multiple configuration layers may create unpredictable screen behavior unless hierarchy rules are clearly defined.



Risk 2: Business Rule Breakage

Hiding fields that are referenced by validations, integrations, or workflows may create system inconsistencies.



Risk 3: Support Complexity

Highly personalized screens may make training and troubleshooting significantly more difficult.



Risk 4: Upgrade and Maintenance Impact

The more configurable the screen framework becomes, the more important governance and configuration management become.



BRD Build Inputs

This requirement will likely generate dedicated BRD sections for:

Detail Screen Configuration Framework

Field Visibility Management

Section Visibility Management

Field Ordering

Section Ordering

Label Customization

Mandatory Field Configuration

Configuration Hierarchy Rules

Role-Based Configuration

User-Based Configuration

Company-Based Configuration

Screen Configuration Administration



Discovery Conclusion

Detail Screen Personalization is not simply a UI customization feature. It is a business configuration capability that allows organizations to tailor data capture processes without modifying application code.

The most critical discovery areas are:

Configuration hierarchy and precedence rules.

Supported screen scope.

Mandatory field validation behavior.

Governance and administration ownership.

Dependency handling for hidden fields.

Label customization strategy.

Role, user, and company-level interaction.

Until these decisions are clarified, the requirement establishes the desired flexibility but does not fully define how screen configuration should be governed and executed across the platform.

Personalization

Conditional Validation

Requirement Overview

The client requires administrators to configure business rules that dynamically control field behavior based on transaction data, user input, or business conditions without requiring code changes.

The requirement specifically allows administrators to configure fields as:

Mandatory

Read Only

Hidden

Validated

based on defined business conditions.

Examples provided include:

PO Number required when Customer is flagged as "PO Required"

Job Site required for Delivery transactions

Rules should be enforced during save operations and present users with clear and actionable validation messages. [RentToRent...overy.xlsx | Excel], [Oct 9.txt | Txt]



Our Understanding

This requirement is not simply about field validation.

The actual business objective is to allow business processes to drive system behavior rather than forcing every user to follow the same static screen design.

Unlike Detail Screen Personalization, which controls how screens look, Conditional Validation controls how screens behave.

This capability allows the system to adapt based on context.

For example:

A PO Number may not be required for every customer.

However, for customers operating under strict procurement processes, creating an agreement without a PO Number may violate internal controls.

Similarly:

A Job Site may be optional when creating a quote but mandatory when scheduling a delivery because physical equipment cannot be dispatched without a destination.

The requirement effectively introduces a configurable business rules engine that sits between the user interface and transaction processing.



Requirement Breakdown

Conditional Mandatory Fields

The system should allow fields to become mandatory when specific business conditions are met.

Examples:

Customer.PORequired = Yes

↓

PO Number becomes mandatory

Transaction Type = Delivery

↓

Job Site becomes mandatory

This ensures required information is collected only when relevant.



Conditional Read-Only Fields

The system should allow fields to become non-editable under defined circumstances.

Examples:

Agreement Status = Active

↓

Customer cannot be changed

Invoice Generated = Yes

↓

Pricing fields become read-only

This protects critical business data from unintended modifications.



Conditional Visibility

The system should allow fields or sections to appear only when required.

Examples:

Insurance Required = Yes

↓

Insurance Section Visible

LDW Applied = No

↓

LDW Section Hidden

This reduces screen complexity and improves usability.



Conditional Validation Rules

The requirement specifically mentions validation based on business conditions.

Examples:

Credit Status = Hold

↓

Agreement Creation Blocked

Insurance Expiry Date < Today

↓

Validation Error

These rules ensure transaction quality and compliance.



Save-Time Enforcement

The requirement explicitly states:

Enforced on save

This means validation occurs before the transaction is committed to the system.

Users must resolve validation failures before proceeding.



Validation Messaging

Error messages should clearly communicate:

What failed

Why it failed

What action is required

Example:

PO Number is required because Customer ABC is configured as PO Required.

rather than:

Validation Failed.



Information Missing / Requirement Gaps

Gap 1: Supported Conditions

The requirement provides examples but does not define the full range of supported conditions.

Questions include:

Field Values

Status Values

User Roles

Branches

Dates

Customer Attributes

The rule engine scope is unclear.



Gap 2: Rule Scope

The requirement does not define where rules can be applied.

Examples:

Customer Master

Equipment Master

Quotes

Agreements

Deliveries

Returns

Invoices

This significantly impacts implementation complexity.



Gap 3: Rule Priority

Multiple rules may conflict.

Example:

Rule A:

Field Visible

Rule B:

Field Hidden

The requirement does not define which rule wins.



Gap 4: Cross-Entity Validation

The examples imply validation may depend on information from other entities.

Example:

Customer Flag

↓

Agreement Validation

The supported relationship depth is undefined.



Gap 5: Error Message Configuration

The requirement requires clear error messages but does not specify whether:

Messages are system generated

Messages are administrator configured

This affects rule administration.



Gap 6: Rule Lifecycle Management

The requirement does not define:

Rule activation

Rule versioning

Rule testing

Rule expiration

These become important as rule volumes grow.



Product & Screen Implications

Based on current understanding, the platform may require a dedicated Business Rules Administration capability.

Rule Definition

Field

Purpose

Rule Name

Business rule identifier

Screen

Target screen

Field

Target field

Rule Type

Mandatory / Hidden / Read Only / Validation

Status

Active / Inactive



Rule Conditions

Field

Purpose

Source Field

Evaluation field

Operator

Equals / Contains / Greater Than

Comparison Value

Validation value

Logic Type

AND / OR



Validation Response

Field

Purpose

Error Message

User guidance

Severity

Warning / Error

Save Blocked

Yes / No



Key Business Decisions Required

Decision 1

What entities support conditional validation?

The business should define MVP scope.



Decision 2

What conditions can be used within rules?

Examples:

Field Values

Customer Attributes

Statuses

User Roles

The supported rule framework must be clearly defined.



Decision 3

How should rule conflicts be resolved?

A rule precedence model is required.



Decision 4

Should administrators be able to configure custom validation messages?

This significantly impacts usability.



Decision 5

Should validation support warnings as well as hard-stop errors?

Example:

Warning

Proceed Anyway

versus

Error

Save Blocked



Decision 6

Should rule execution be audited?

This may become important for compliance-sensitive processes.



Product Risks & Ambiguities

Risk 1: Rule Explosion

As business users gain flexibility, hundreds of rules may be created across modules.

Without governance, administration may become difficult.



Risk 2: Conflicting Rules

Multiple rules affecting the same field may create unpredictable behavior.

A clear evaluation hierarchy is required.



Risk 3: Performance Impact

Complex cross-entity validation rules may affect transaction save performance.



Risk 4: User Frustration

Poorly designed validations may create excessive system blocking and reduce operational efficiency.

Clear error messaging becomes critical.



BRD Build Inputs

This requirement will likely generate dedicated BRD sections for:

Conditional Validation Framework

Business Rule Engine

Mandatory Field Rules

Read-Only Rules

Visibility Rules

Cross-Entity Validation Rules

Save-Time Validation Processing

Validation Messaging

Rule Administration

Rule Conflict Resolution

Rule Audit & Governance



Discovery Conclusion

Conditional Validation is not simply a field validation feature. It is a configurable business rules framework that allows the platform to enforce company-specific operational policies without requiring software changes.

The most critical discovery areas are:

Supported condition types.

Supported modules and screens.

Rule precedence and conflict resolution.

Validation message management.

Warning versus error behavior.

Cross-entity validation capabilities.

Rule governance and administration.

Until these decisions are clarified, the requirement establishes the need for dynamic business rule enforcement but does not fully define how the rule engine should evaluate, prioritize, and execute validation logic across the rental platform.



Post Billing / Pre Billing

Billing Methods

Requirement Overview

The client requires the system to support different billing arrangements for rental agreements. The billing method should determine whether a customer is invoiced before equipment usage (Pre-Billing) or after equipment usage (Post-Billing). The system should also support multiple billing cycles including Weekly, 28-Day, Monthly, and Calendar Month billing.



Our Understanding

This requirement is not simply about invoice generation.

The actual business need is to support different commercial agreements between the rental company and its customers.

Different customers may have different billing expectations based on their relationship with the rental company, credit standing, contract terms, and internal accounting processes.

The billing method selected on a rental agreement will become the foundation for:

Invoice generation

Revenue realization

Customer payment expectations

Credit exposure calculations

Accounts receivable processes



Requirement Breakdown

Billing Type

Pre Billing

Customer is billed before rental consumption.

Post Billing

Customer is billed after rental consumption.

Billing Frequency

Weekly Billing

28-Day Billing

Monthly Billing

Calendar Month Billing

Billing Control

Billing method selection

Billing cycle selection

Billing schedule determination

Invoice triggering



Information Missing / Requirement Gaps

Gap 1: Ownership of Billing Method

The requirement does not specify where billing preferences originate.

Possible options:

Customer Level

Agreement Level

Customer Default with Agreement Override

This decision will significantly impact product design.





Gap 3: Agreement Changes

Behavior is not defined when:

Agreement is extended

Equipment is returned early

Equipment is swapped

Rental period changes

These scenarios directly impact billing calculations.



Gap 4: Invoice Generation Process

The requirement specifies billing methods but does not define:

Automatic invoice generation

Scheduled invoice generation

User-triggered invoice generation



Product & Screen Implications

Based on current understanding, the Agreement screen will likely require a Billing section.

Potential fields:

Field

Purpose

Billing Method

Pre-Bill / Post-Bill

Billing Cycle

Weekly / Monthly / Calendar Month / 28-Day

First Billing Date

Initial billing date

Next Billing Date

Future billing cycle

Billing Start Date

Start of billing period

Billing End Date

End of billing period

Additional fields may emerge after business clarification.



Key Business Decisions Required

Decision 1

Where should billing preferences be maintained?

Customer

Agreement

Both



Decision 2

Can users override the default billing method during agreement creation?



Decision 3

What is the exact business definition of:

Monthly Billing

Calendar Month Billing

28-Day Billing



Decision 4

How should billing schedules be adjusted when agreements are modified?



Decision 5

How should invoices be generated?

Automatically

Scheduled Batch

User Initiated



BRD Build Inputs

This requirement will likely result in dedicated BRD sections for:

Billing Configuration

Agreement Billing Setup

Billing Schedule Logic

Invoice Generation Process

Billing Exceptions and Adjustments

Revenue and AR Impact



Discovery Conclusion

The current requirement clearly establishes the need for multiple billing methods and billing cycles. However, it only defines the business capability at a high level. Additional clarification is required around billing ownership, schedule generation, invoice processing, and agreement amendment handling before the feature can be fully designed and developed.



Rental Agreements

Agreement Level Pricing

Requirement Overview

The client requires a Rental Agreement to serve as the formal rental contract between the rental company and the customer. The agreement captures commercial, operational, and billing information including customer, job site, purchase order, equipment being rented, rental rates, billing method, charges, and LDW/insurance.

The agreement also supports pricing adjustments at the agreement level and becomes the primary transaction that drives:

Billing

Off-Rent Processing

Equipment Returns

Invoice Generation



Our Understanding

This requirement is not simply about creating a rental contract.

The Rental Agreement appears to be the core transaction document of the entire rental lifecycle.

If we look at the overall Sprint 2 process, everything eventually converges into the Rental Agreement.

Quote

 ↓

Reservation

 ↓

Rental Agreement

 ↓

Billing

 ↓

Off Rent

 ↓

Return

 ↓

Invoice

Unlike Quotes, which are commercial proposals, and Reservations, which are fleet commitments, the Agreement represents the legally and operationally active rental transaction.

Once an agreement is created:

Equipment is considered rented

Pricing becomes active

Billing starts

Credit exposure increases

Fleet availability changes

Returns are tracked against it

This makes the Rental Agreement one of the most important entities in the entire platform.



Requirement Breakdown

Agreement Header Information

The agreement must establish the commercial relationship between:

Customer

Job Site

Rental Company

and serve as the official rental contract.



Equipment Rental Information

Agreement should contain:

Equipment being rented

Quantity

Rental period

Units out

This becomes the official record of what has been placed on rent.



Agreement Level Pricing

The requirement specifically highlights:

Agreement Level Pricing

This suggests pricing can be controlled at the agreement level rather than relying entirely on quote pricing or standard rate cards.

Potential examples:

Customer-specific negotiated rate

Project-specific pricing

Contract pricing

Manual pricing adjustments



Billing Configuration

Agreement contains:

Billing Method

Billing Frequency

Applicable Charges

These values will later drive invoice generation.



LDW / Insurance Management

Agreement should identify:

Customer Insurance

LDW Application

Related charges

This becomes the operational source for insurance validation and billing.



Operational Lifecycle Management

The agreement acts as the source transaction for:

Billing

Off-Rent

Return Processing

This means downstream rental activities are tied back to the agreement.



Information Missing / Requirement Gaps

Gap 1: Agreement Pricing Authority

The requirement states:

Supports agreement-level pricing extensions

However it does not define:

Can agreement pricing override quote pricing?

Can agreement pricing override standard rates?

Who can approve pricing changes?

This is a major commercial control decision.



Gap 2: Agreement Creation Source

The requirement does not specify whether agreements can be created from:

Quote

Reservation

Direct Creation

Understanding creation paths is important for workflow design.



Gap 3: Agreement Lifecycle

The agreement's status model is not defined.

Potential statuses may include:

Draft

Active

Off Rent

Closed

Cancelled

Business rules are currently missing.



Gap 4: Pricing Change Management

The requirement references pricing extensions but does not define:

When pricing can be modified

Who can modify pricing

Whether billing history is impacted

This is especially important for long-term rentals.



Gap 5: Multi-Equipment Pricing Rules

The requirement does not clarify:

Can each line have different pricing?

Can agreement-level discounts be applied?

Can customer-specific pricing override individual equipment rates?



Gap 6: Agreement Amendments

Rental agreements frequently change during execution.

The requirement does not define behavior when:

Equipment is added

Equipment is removed

Rental duration changes

Rates are renegotiated

These scenarios directly impact billing.



Product & Screen Implications

Based on current understanding, the Agreement screen may require multiple sections.

Customer Information

Field

Purpose

Agreement Number

Unique identifier

Customer

Renting customer

Job Site

Rental location

PO Number

Customer purchase order

Agreement Date

Contract date



Equipment Section

Field

Purpose

Equipment

Rented asset

Quantity

Units rented

Rental Start Date

Rental commencement

Rental End Date

Planned end date

Unit Status

Active rental tracking



Pricing Section

Field

Purpose

Rental Rate

Applied rate

Pricing Source

Standard/Contract/Override

Misc Charges

Additional charges

LDW Charges

Protection charges

Agreement Discount

Commercial adjustment



Billing Section

Field

Purpose

Billing Method

Pre/Post Billing

Billing Cycle

Weekly/Monthly/etc.

Next Billing Date

Future billing event



Key Business Decisions Required

Decision 1

What takes precedence when pricing differs?

Standard Rate

Quote Price

Contract Price

Agreement Price

A pricing hierarchy is required.



Decision 2

Can agreement pricing be changed after activation?

If yes:

Who can do it?

Does approval apply?



Decision 3

Can agreements be created without a reservation?

This impacts process design significantly.



Decision 4

How should equipment additions and removals be handled after agreement activation?

These are common rental business scenarios.



Decision 5

What triggers the agreement status transition?

Examples:

Equipment Dispatch

Customer Signature

First Billing Event

Business rules required.



Decision 6

Should agreement modifications automatically impact future invoices?

This directly affects billing accuracy.



Product Risks & Ambiguities

Risk 1: Undefined Pricing Hierarchy

Multiple pricing sources exist across the rental lifecycle:

Rate Master

Quote

Reservation

Agreement

Without a hierarchy, pricing conflicts will occur.



Risk 2: Agreement Amendment Complexity

Long-term rentals frequently require modifications.

Undefined amendment behavior may create billing inconsistencies.



Risk 3: Billing Dependency

The agreement becomes the source for invoice generation.

Any ambiguity in pricing or billing setup will directly impact revenue calculations.



Risk 4: Contract vs Operational Data

The requirement combines:

Commercial information

Operational information

Billing information

Clear ownership and lifecycle rules are required.



BRD Build Inputs

This requirement will likely generate dedicated BRD sections for:

Agreement Creation

Agreement Lifecycle Management

Agreement-Level Pricing

Pricing Override Rules

Equipment Rental Tracking

Billing Configuration

LDW & Insurance Processing

Agreement Amendment Rules

Off-Rent Processing

Return Processing

Agreement-to-Invoice Integration



Discovery Conclusion

The Rental Agreement is not merely another transaction screen. It appears to be the central operational and financial record within the rental platform.

The most critical discovery areas are:

Pricing hierarchy and override rules.

Agreement lifecycle and statuses.

Agreement amendment handling.

Billing ownership and invoice impact.

Quote/Reservation-to-Agreement conversion behavior.

Long-term rental pricing adjustment scenarios.

Until these areas are clarified, the requirement defines the role of the agreement but does not fully define how agreement pricing, billing, and lifecycle management should operate within the product.



Rental Deliveries

Delivery Management

Requirement Overview

The client requires the ability to schedule, execute, and track equipment deliveries and pickups between rental locations and customer job sites. The delivery process should update equipment status, record operational delivery details, and capture proof of delivery information including customer signatures, photos, and meter readings.

The delivery process acts as the operational handoff between a signed rental agreement and actual equipment usage by the customer.



Our Understanding

This requirement is not simply about dispatching a truck.

The actual business objective is to establish a controlled chain of custody for rental equipment.

Up until the delivery stage, equipment exists only as a commercial commitment through Quotes, Reservations, and Agreements. Delivery is the moment where physical responsibility for the equipment transitions from the rental company to the customer.

From a rental operations perspective, this process is extremely important because it establishes:

When equipment left company control

Where equipment was delivered

What condition it was delivered in

What meter/hours reading existed at delivery

Who accepted delivery

Whether the customer disputes the delivery later

The delivery record ultimately becomes a critical reference point for:

Billing

Damage claims

Insurance claims

LDW disputes

Returns processing

Utilization tracking



Requirement Breakdown

Delivery Scheduling

The system should support planning deliveries based on:

Customer

Job Site

Agreement

Requested Delivery Date

This allows operations teams to organize fleet movement activities.



Equipment Dispatch

The system should identify equipment that is being moved to the customer site.

This includes:

Serialized Equipment

Configurations

Attachments

Accessories

The complete rental package should be tracked.



Status Management

The requirement explicitly mentions status updates.

Potential delivery-related statuses may include:

Available

↓

Reserved

↓

Scheduled for Delivery

↓

In Transit

↓

Delivered

↓

On Rent

The exact status model requires business clarification.



Proof of Delivery (POD)

The requirement identifies three proof mechanisms:

Customer Signature

Proof that the customer accepted delivery.



Delivery Photos

Evidence of equipment condition and site delivery.



Meter Reading

Captures operating hours, mileage, or usage metrics at the moment of delivery.

This becomes important for:

Usage billing

Damage disputes

Return comparisons



Pickup Management

The requirement references delivery and pickup.

This suggests the same process may support:

Delivery to customer

Retrieval from customer

as part of the rental lifecycle.



Information Missing / Requirement Gaps

Gap 1: Delivery Planning Model

The requirement states:

schedules delivery

However it does not define:

Who schedules deliveries

Whether route planning exists

Whether vehicle assignments are required

Whether driver assignments are required

The operational dispatch model is unclear.



Gap 2: Delivery Status Lifecycle

The requirement references status updates but does not define:

Available

Dispatched

Delivered

On Rent

or any other statuses.

The complete lifecycle is currently missing.



Gap 3: Partial Deliveries

The requirement does not define behavior when:

Only some equipment is delivered

Configurations are missing

Equipment substitutions occur

These are common rental scenarios.



Gap 4: Delivery Failure Scenarios

No behavior is defined when:

Customer is unavailable

Site is inaccessible

Delivery is refused

Incorrect equipment is delivered

These exceptions require operational handling.



Gap 5: Meter Reading Requirements

The requirement mentions meter readings but does not define:

Which equipment requires them

Whether readings are mandatory

Whether validation applies

This directly impacts future billing and returns.



Gap 6: Pickup Process Ownership

The requirement combines delivery and pickup but does not clarify whether both follow the same workflow or different workflows.



Product & Screen Implications

Based on current understanding, a Delivery Management screen may require:

Delivery Information

Field

Purpose

Delivery Number

Unique delivery identifier

Agreement Number

Associated rental agreement

Customer

Delivery customer

Job Site

Delivery location

Delivery Date

Scheduled delivery date

Delivery Status

Current delivery state



Equipment Information

Field

Purpose

Equipment Number

Delivered asset

Configuration Items

Attachments/accessories

Quantity

Units delivered

Unit Status

Fleet status update



Proof of Delivery

Field

Purpose

Customer Signature

Delivery acceptance

Delivery Photos

Visual proof

Meter Reading

Usage baseline

Delivery Notes

Exceptions/comments



Key Business Decisions Required

Decision 1

When should equipment officially become "On Rent"?

Possible options:

Agreement Creation

Dispatch

Customer Acceptance

Delivery Completion

This affects billing and utilization.



Decision 2

Is proof of delivery mandatory before delivery completion?

The requirement references POD but does not define enforcement.



Decision 3

What happens when delivery is partially completed?

Operational policy is required.



Decision 4

Can equipment substitutions occur during delivery?

This is common in rental businesses when planned equipment becomes unavailable.



Decision 5

Which equipment categories require meter readings?

Not all rental assets have usage meters.



Decision 6

How should pickup operations differ from delivery operations?

The requirement currently treats them as a combined process.



Product Risks & Ambiguities

Risk 1: Undefined On-Rent Trigger

Billing, utilization, and availability calculations depend on knowing exactly when equipment becomes active.

This trigger is not currently defined.



Risk 2: Incomplete Proof of Delivery Rules

The requirement identifies signatures, photos, and meter readings but does not define whether they are mandatory or optional.



Risk 3: Delivery Exception Handling

Failed or partial deliveries are not addressed.

Without exception workflows, operational users may create inconsistent records.



Risk 4: Pickup and Delivery Complexity

Although grouped together, delivery and pickup often have different operational requirements and business rules.



BRD Build Inputs

This requirement will likely generate dedicated BRD sections for:

Delivery Scheduling

Equipment Dispatch Management

Delivery Status Lifecycle

Proof of Delivery (POD)

Meter Reading Capture

Photo Capture Requirements

Customer Acceptance Process

Partial Delivery Handling

Pickup Management

Delivery Exception Handling

Delivery-to-Agreement Integration



Discovery Conclusion

The Delivery Management capability is not merely a logistics activity. It represents the operational transition point where equipment moves from company control into customer use.

The most critical discovery areas are:

Equipment status lifecycle.

On-rent activation rules.

Proof of delivery requirements.

Meter reading validation rules.

Partial and failed delivery scenarios.

Pickup process behavior.

Delivery scheduling and dispatch ownership.

Until these decisions are clarified, the requirement establishes the operational objective but does not fully define how delivery execution, proof capture, and equipment handoff should function within the rental platform.



Rental Invoices

Contract Based Invoice Processing

Requirement Overview

The client requires the system to generate customer invoices directly from active rental agreements based on the configured billing method and billing cycle.

Invoice generation should support:

Scheduled Cycle Billing

Final Billing upon Return/Close

The invoice should consolidate all applicable charges including:

Rental Charges

Misc Charges

LDW Charges

Sales Items

Taxes

The process should also support credit memos, rebills, and financial posting to Accounts Receivable (AR) and General Ledger (GL).

This capability represents the final monetization step of the rental lifecycle. 



Our Understanding

This requirement is not simply about generating an invoice document.

The actual business objective is to convert rental activity into financial transactions that can be collected, accounted for, and reported.

If we look across the Sprint 2 lifecycle:

Quote

↓

Reservation

↓

Agreement

↓

Delivery

↓

Billing

↓

Return

↓

Invoice

↓

AR Collection

Everything ultimately converges into invoice generation.

The invoice process acts as the financial interpretation of the rental agreement.

The system is expected to determine:

What should be billed

When it should be billed

How much should be billed

Whether adjustments are required

How financial records should be updated

Unlike Rental Agreements, which define commercial terms, Invoice Processing executes those terms financially.



Requirement Breakdown

Cycle Billing

The requirement explicitly supports recurring billing.

Examples:

Weekly Billing

Monthly Billing

Calendar Month Billing

28-Day Billing

Invoices should be generated based on the billing configuration defined on the agreement.



Final Billing

The requirement also supports final invoicing when:

Equipment is returned

Agreement is closed

This invoice may include charges that were unknown during regular billing cycles.

Examples:

Meter Overages

Fuel Charges

Cleaning Charges

Damage Charges



Rental Revenue Billing

Invoice generation should include rental revenue based on:

Rental Rates

Billing Period

Agreement Terms



Misc Charge Billing

Miscellaneous charges carried from:

Quote

Reservation

Agreement

should appear on invoices where applicable.



LDW Billing

LDW charges should be invoiced according to agreement rules and billing cycles.

This creates a dependency on the LDW process.



Sales Item Billing

The requirement indicates invoices may contain non-rental sales items.

Examples may include:

Consumables

Safety Equipment

Parts

Accessories

These must be billed alongside rental activity.



Tax Calculation

The invoice must include applicable taxes based on configured tax rules.



Credit Memo Processing

The system should support invoice corrections through credit memos.

Typical scenarios:

Billing Error

Rate Adjustment

Returned Equipment Adjustment

Customer Dispute Resolution



Rebill Processing

The requirement explicitly references rebilling.

This suggests corrected invoices can be regenerated after adjustments are made.



Financial Posting

Generated invoices should update:

Accounts Receivable

General Ledger

This creates the accounting impact of the rental transaction.



Information Missing / Requirement Gaps

Gap 1: Invoice Trigger Logic

The requirement states:

cycle billing or final invoice

However trigger rules are not defined.

Questions requiring clarification:

Scheduled Batch Job?

Manual User Trigger?

Automatic Event Trigger?

This directly impacts system design.



Gap 2: Invoice Consolidation Rules

The requirement does not specify:

One invoice per agreement?

One invoice per customer?

Consolidated invoices across agreements?

This is a major commercial decision.



Gap 3: Billing Period Determination

The requirement supports multiple billing methods.

However billing cutoff rules are not defined.

Example:

Monthly Billing

Questions:

Calendar Month?

Anniversary Date?

Fixed Billing Date?

These rules impact invoice calculations.



Gap 4: Credit Memo Governance

The requirement supports credit memos but does not define:

Who can create them?

Approval requirements?

Financial thresholds?

This creates audit and control implications.



Gap 5: Rebill Process

Rebilling is mentioned but not defined.

Questions include:

Does rebill replace the original invoice?

Does rebill require credit memo first?

Can partial rebills occur?



Gap 6: Financial Integration Scope

The requirement references AR and GL posting but does not define:

Posting timing

Posting failures

Accounting mappings

Branch-specific accounting



Gap 7: Partial Return Billing

The requirement does not define how billing behaves when:

Some equipment is returned

Some equipment remains on rent

This is a common rental business scenario.



Product & Screen Implications

Based on current understanding, Invoice Processing will likely require:

Invoice Header

Field

Purpose

Invoice Number

Unique invoice identifier

Customer

Billing customer

Agreement Number

Source agreement

Invoice Date

Billing date

Billing Period

Period being billed

Invoice Type

Cycle / Final / Rebill



Invoice Charges

Field

Purpose

Rental Charges

Agreement rental value

Misc Charges

Additional charges

LDW Charges

Protection charges

Sales Items

Non-rental items

Tax Amount

Calculated taxes

Total Invoice Value

Final amount due



Financial Controls

Field

Purpose

AR Posting Status

Receivable creation

GL Posting Status

Accounting entry

Credit Memo Reference

Adjustment tracking

Rebill Reference

Corrected invoice tracking



Key Business Decisions Required

Decision 1

What should trigger invoice generation?

Scheduled Billing

User Initiated Billing

Automated Billing Events



Decision 2

Should invoices be generated:

Per Agreement

Per Customer

Per Job Site

This affects customer billing experience significantly.



Decision 3

What is the process for invoice corrections?

The relationship between:

Credit Memo

Rebill

Original Invoice

must be clearly defined.



Decision 4

How should final billing interact with Return Processing?

Examples:

Immediate Invoice

Post Inspection Invoice

Post Approval Invoice



Decision 5

How should partially returned equipment be billed?

This scenario is not currently addressed.



Decision 6

When should AR and GL posting occur?

Immediately

End of Day

Batch Process

Accounting behavior requires clarification.



Product Risks & Ambiguities

Risk 1: Billing Logic Inconsistency

Invoice calculations depend on multiple upstream modules:

Agreement Pricing

Billing Methods

LDW

Misc Charges

Returns

Any inconsistency will directly impact revenue.



Risk 2: Credit Memo Control

Without clear approval rules, invoice adjustments may introduce financial audit risks.



Risk 3: Final Billing Disputes

Final invoices often contain:

Fuel Charges

Cleaning Charges

Damage Charges

Overage Charges

Without strong supporting evidence, customer disputes may increase.



Risk 4: Consolidated Billing Requirements

Enterprise customers frequently require consolidated invoicing.

The current requirement does not define whether this capability is needed.



BRD Build Inputs

This requirement will likely generate dedicated BRD sections for:

Invoice Generation Engine

Cycle Billing Processing

Final Invoice Processing

Rental Charge Calculation

Misc Charge Billing

LDW Billing

Tax Calculation

Credit Memo Processing

Rebill Processing

AR Integration

GL Integration

Invoice Status Lifecycle

Invoice Exception Handling



Discovery Conclusion

Contract Based Invoice Processing is not merely a document generation capability. It is the financial execution layer of the rental platform and represents the point where operational activity is converted into revenue, receivables, and accounting transactions.

The most critical discovery areas are:

Invoice trigger mechanisms.

Invoice consolidation strategy.

Billing period rules.

Credit memo and rebill governance.

Return-to-invoice interaction.

Partial return billing scenarios.

AR and GL posting behavior.

Until these decisions are clarified, the requirement establishes the desired financial outcome but does not fully define how billing, corrections, and accounting integration should operate within the platform.



Rental Quotes

Quote Level Pricing

Requirement Overview

The client requires the ability to create rental quotations that capture equipment rental pricing before a reservation or rental agreement is created. The quote should support rate selection, miscellaneous charges, LDW (Loss Damage Waiver), and estimated taxes. Quotes should be shareable with customers, maintain revision history through versioning, and be convertible into Reservations or Rental Agreements while retaining approved pricing.



Our Understanding

This requirement is not simply about generating a quote document.

The actual business objective is to establish a commercial offer that becomes the foundation for the rental transaction lifecycle.

The quote acts as the first formal commercial commitment between the rental company and the customer. It allows the sales team to propose equipment, pricing, charges, and protection plans before operational commitment of fleet occurs.

A key expectation appears to be that pricing negotiated during the quote stage should remain intact as the transaction progresses through Reservation and Agreement creation. This prevents rework, pricing discrepancies, and customer disputes.

Unlike Reservations, which focus on fleet commitment, Quotes focus on commercial negotiation and pricing validation.



Requirement Breakdown

Equipment Pricing

The quote should allow users to select rental equipment and determine applicable rental rates.

Potential rate structures may include:

Daily Rate

Weekly Rate

Monthly Rate

Custom Contract Rate



Quote-Level Charges

The quote should support additional commercial charges such as:

Misc Charges

Delivery Charges

Pickup Charges

Administrative Charges

These charges contribute to the total estimated rental cost.



LDW (Loss Damage Waiver)

The quote should allow LDW charges to be included during quotation.

This allows customers to understand protection costs before agreement creation.



Estimated Tax Calculation

The quote should provide estimated tax values to present a more accurate commercial proposal.

This is likely an estimate rather than a final tax calculation.



Quote Versioning

The requirement specifically mentions quote revisions.

This implies:

Quote V1

Quote V2

Quote V3

Customers often negotiate pricing, quantities, equipment, and rental duration before acceptance.

The system should preserve revision history.



Quote Distribution

Quotes should be:

Printable

Emailable

This suggests customer-facing quote documents are required.



Quote Conversion

Quotes should convert into:

Reservation

Rental Agreement

while retaining previously approved pricing.



Information Missing / Requirement Gaps

Gap 1: Rate Selection Logic

The requirement mentions "rate selection" but does not define:

Where rates originate

Whether users can override rates

Whether customer-specific rates exist

Whether contract pricing supersedes standard pricing

This is a significant pricing design gap.



Gap 2: Quote Lifecycle

The requirement does not define quote statuses.

Potential statuses may include:

Draft

Sent

Accepted

Rejected

Expired

Converted

A defined quote lifecycle is needed.



Gap 3: Version Control Rules

Versioning is mentioned, but behavior is unclear.

Business clarification required:

Can old versions be edited?

Which version is considered active?

Can accepted quotes be revised?



Gap 4: Pricing Lock Rules

The requirement states pricing should carry forward.

However it does not define:

Can pricing be modified during Reservation?

Can pricing be modified during Agreement?

Should users be warned if pricing changes?

This impacts pricing governance.



Gap 5: Quote Expiration

The requirement does not specify:

Quote validity period

Pricing expiration rules

Renewal process

Most rental quotes are valid for a limited duration.



Gap 6: Equipment Availability Validation

The requirement focuses on pricing but does not clarify whether:

Availability is checked during quoting

Availability is only checked during reservation

This affects customer expectations and operational planning.



Product & Screen Implications

Based on current understanding, a Rental Quote screen may require:

Field

Purpose

Quote Number

Unique quote identifier

Customer

Customer receiving quote

Job Site

Rental location

Quote Date

Creation date

Expiry Date

Validity period

Equipment Lines

Equipment being quoted

Rate Type

Daily/Weekly/Monthly/etc.

Rental Rate

Selected pricing

Misc Charges

Additional charges

LDW Charges

Protection charges

Estimated Tax

Estimated tax value

Quote Status

Lifecycle tracking

Version Number

Revision tracking

Total Estimated Value

Customer proposal amount

Additional fields may emerge after pricing and workflow discussions.



Key Business Decisions Required

Decision 1

What pricing source should the quote use?

Standard Rates

Customer Contract Rates

Special Pricing

Manual Pricing



Decision 2

Can sales users override rental pricing during quote creation?

If yes, what approval controls are required?



Decision 3

What should happen when pricing changes after a quote has already been issued?



Decision 4

Should availability be validated during quote creation or only during reservation creation?

This has a major impact on customer expectations.



Decision 5

What is the lifecycle of a quote?

The business should define status transitions and conversion rules.



Decision 6

When converting a quote, should all commercial details be locked and inherited automatically?

This includes:

Rates

Misc Charges

LDW

Tax assumptions



Product Risks & Ambiguities

Risk 1: Pricing Drift

If quote pricing is not properly inherited into Reservations and Agreements, customer disputes may occur.



Risk 2: Undefined Versioning Rules

Version control can become complex if the active version is not clearly identified.



Risk 3: Availability vs Pricing Expectations

Customers may assume quoted equipment is available even if availability has not been checked.

Business expectations need clarification.



Risk 4: Quote-to-Agreement Consistency

Any differences between quoted pricing and agreement pricing could create contractual issues.



BRD Build Inputs

This requirement will likely generate dedicated BRD sections for:

Quote Creation

Equipment Pricing Selection

Quote-Level Charges

LDW Processing

Estimated Tax Calculation

Quote Version Management

Quote Distribution

Quote Status Lifecycle

Quote-to-Reservation Conversion

Quote-to-Agreement Conversion

Pricing Carry-Forward Rules



Discovery Conclusion

The requirement establishes the need for a commercial quotation engine that allows sales teams to create, revise, and share rental proposals before operational commitment occurs.

The most important discovery areas are:

Pricing source and override rules.

Quote lifecycle and statuses.

Version management behavior.

Pricing inheritance rules.

Quote validity and expiry rules.

Relationship between quoting and equipment availability.

The requirement clearly defines the desired business outcome, but additional clarification is required before the quoting workflow, pricing governance model, and conversion process can be fully designed.



Rental Reservations

Multi Equipment and Configuration Rentals

Requirement Overview

The client requires the ability to create rental reservations for one or more equipment items for a specified customer, job site, and rental period. Reservations may be created using either:

Cat/Class-based selection (reserve equipment type)

Specific Unit selection (reserve a known asset)

The system should validate equipment availability, reserve fleet capacity for the requested period, and allow the reservation to be converted into a rental agreement.



Our Understanding

This requirement is not simply about booking equipment.

The actual business objective is to allow the rental company to commit fleet availability to a customer before equipment is dispatched.

A reservation acts as a promise between the rental company and the customer that specific equipment, or equipment of a specific category, will be available during the requested rental period.

This capability sits between the commercial process (Quote) and the contractual process (Rental Agreement).

The reservation process helps operations teams plan fleet utilization, avoid double-booking, and ensure that equipment availability is aligned with customer demand.

In many cases, customers reserve equipment weeks or months before the actual rental start date, making reservation management a critical operational function.



Requirement Breakdown

Customer Reservation Creation

Reservation should be created against:

Customer

Job Site

Rental Period



Equipment Selection

The requirement supports two reservation methods:

Cat/Class Reservation

Customer reserves equipment type.

Example:

3 x 20KVA Generators

2 x Excavators

Specific units are not yet assigned.



Specific Unit Reservation

Customer reserves a known equipment asset.

Example:

Generator #GEN-1024

Excavator #EX-221

Specific asset is committed.



Configuration Reservation

Reservations may include equipment configurations.

Examples:

Generator + Fuel Tank

Excavator + Bucket Attachment

Compressor + Air Hose Kit

Configuration availability becomes part of reservation validation.



Availability Validation

System should verify:

Equipment availability

Configuration availability

Date availability

before reservation confirmation.



Fleet Commitment

Once reserved, equipment capacity should be committed against the requested dates.

This prevents the same equipment from being promised to multiple customers.



Reservation to Agreement Conversion

Reservation should be converted into a Rental Agreement when the rental is confirmed.

The conversion process should retain:

Customer

Job Site

Equipment

Configuration

Rental Dates



Information Missing / Requirement Gaps

Gap 1: Reservation Ownership Model

The requirement does not clarify whether reservations are:

Branch specific

Company wide

Multi-location

This impacts availability checks.



Gap 2: Availability Rules

The requirement states:

Checks availability

However availability calculation is undefined.

Questions requiring clarification:

Does availability consider reservations?

Does availability consider active agreements?

Does availability consider equipment under maintenance?

Does availability consider equipment in transit?

These rules directly impact reservation accuracy.



Gap 3: Cat/Class Allocation Logic

The requirement allows reservation by Cat/Class.

However it does not explain:

When specific units are assigned.

Who assigns them.

Whether assignment is automatic or manual.

This is a significant operational decision.



Gap 4: Reservation Status Lifecycle

The requirement does not define reservation states.

Potential statuses may include:

Draft

Reserved

Confirmed

Converted

Cancelled

Business lifecycle requires clarification.



Gap 5: Reservation Modification Rules

The behavior is undefined when:

Rental dates change

Equipment quantity changes

Customer changes

Job site changes

These events may trigger availability recalculations.



Gap 6: Expiry Rules

The requirement does not specify whether reservations expire.

Example:

Customer reserves equipment but never proceeds.

Questions:

Does reservation remain active indefinitely?

Is there an expiry date?

Are reminders required?



Product & Screen Implications

Based on current understanding, a Reservation screen will likely require:

Field

Purpose

Reservation Number

Unique identifier

Customer

Reserving customer

Job Site

Delivery location

Reservation Date

Reservation creation date

Rental Start Date

Requested start

Rental End Date

Requested end

Reservation Type

Cat/Class or Specific Unit

Equipment Selection

Reserved equipment

Configuration Selection

Reserved accessories/configurations

Quantity

Requested quantity

Availability Status

Available / Not Available

Reservation Status

Lifecycle status

Notes

Additional requirements

Additional operational fields may emerge after discovery.



Key Business Decisions Required

Decision 1

Can customers reserve by:

Category/Class only

Specific Unit only

Both

The requirement currently suggests both, but operational behavior needs validation.



Decision 2

At what stage should specific equipment be allocated?

During reservation

During agreement creation

During dispatch

This significantly impacts fleet management.



Decision 3

What should availability calculations include?

Active Reservations

Active Agreements

Maintenance

Transfers

Deliveries

A definitive availability model is required.



Decision 4

Can users override availability warnings?

Business policy required.



Decision 5

What should happen when reservation dates are modified after confirmation?

Availability may need recalculation.



Decision 6

Should reservations automatically expire if not converted into agreements?

Business policy required.



Product Risks & Ambiguities

Risk 1: Double Booking

If availability logic is not clearly defined, the same equipment may be promised to multiple customers.



Risk 2: Category vs Unit Reservation

The requirement supports both reservation models, but operational allocation rules are currently undefined.



Risk 3: Configuration Availability

Equipment may be available while required configurations are not.

The system must determine whether reservations validate only equipment or complete configurations.



Risk 4: Reservation Conversion

The conversion process from Reservation to Agreement is mentioned but not defined.

Business rules around data inheritance and validation are required.



BRD Build Inputs

This requirement will likely generate dedicated BRD sections for:

Reservation Creation

Cat/Class Reservations

Specific Unit Reservations

Configuration Reservations

Availability Validation

Fleet Commitment Logic

Reservation Status Management

Reservation Modification Rules

Reservation to Agreement Conversion



Discovery Conclusion

The requirement establishes the need for a structured reservation process that allows customers to secure equipment and configurations before rental execution.

However, the requirement currently defines the business outcome rather than the operational mechanics.

The most important discovery areas are:

Availability calculation rules.

Category vs specific unit allocation strategy.

Reservation lifecycle and statuses.

Reservation expiry and modification rules.

Reservation-to-agreement conversion behavior.

Configuration availability validation.

These decisions will determine how the reservation engine, fleet planning process, and agreement conversion workflow are ultimately designed.



Rental Returns

Rental Return Processing

Requirement Overview

The client requires the ability to process returned rental equipment and formally close the rental usage period. During return processing, the system should capture operational return details such as return date/time and meter readings, calculate all applicable final charges, and update equipment status back into the fleet.

The return process is also responsible for identifying additional billable events such as:

Rental beyond expected return date

Meter overages

Fuel shortages

Cleaning requirements

Equipment damage



Our Understanding

This requirement is not simply about marking equipment as returned.

The actual business objective is to determine the true financial and operational outcome of the rental transaction.

Up until the return event, many costs remain estimated.

Only when equipment comes back can the business accurately determine:

How long the equipment was actually rented

How much it was actually used

Whether fuel was returned correctly

Whether cleaning is required

Whether damage occurred

In many rental businesses, the return process is one of the most financially sensitive processes because it often generates additional revenue or customer disputes.

Unlike Delivery, which establishes the starting condition of the rental, Return Processing establishes the ending condition.



Requirement Breakdown

Return Capture

The system should record:

Return Date

Return Time

Returning Location

Returned Equipment

This establishes the official rental end point.



Meter Reading Capture

The requirement specifically references meter readings.

Examples:

Engine Hours

Runtime Hours

Mileage

Usage Cycles

The return reading will likely be compared against the delivery reading captured during Delivery Management.



Rental Charge Finalization

The system should determine final rental charges based on:

Agreement Terms

Actual Return Date

Actual Return Time

This becomes the basis for final invoicing.



Meter Overage Calculation

The requirement specifically mentions meter overages.

Example:

Agreement Includes:

160 Hours

Actual Usage:

210 Hours

Excess Usage:

50 Hours

Additional charges may apply.



Fuel Charge Assessment

The return process should identify fuel shortages.

Example:

Equipment Delivered:

Full Tank

Equipment Returned:

Half Tank

Additional fuel recovery charges may be applied.



Cleaning Charge Assessment

Equipment condition may require:

Basic Cleaning

Deep Cleaning

Site Debris Removal

Applicable cleaning fees may be added.



Damage Assessment

The requirement explicitly includes damage charges.

The return process becomes the trigger for:

Damage Identification

Repair Cost Assessment

Customer Charge Determination



Fleet Status Update

Once return processing is completed, equipment status should be updated.

Potential status transition:

On Rent

↓

Returned

↓

Inspection

↓

Available

The exact lifecycle requires clarification.



Information Missing / Requirement Gaps

Gap 1: Return Inspection Process

The requirement references damage charges but does not explain:

How damage is identified

Who performs inspection

Whether inspection is mandatory

This appears to be a significant missing process.



Gap 2: Return vs Off-Rent Relationship

The requirement references returns, while Sprint 2 also contains Off-Rent functionality.

Business clarification is needed regarding:

Difference between Off-Rent and Return

Sequence of events

Ownership of each process



Gap 3: Meter Overage Rules

The requirement mentions meter overage calculations but does not define:

Included usage limits

Overage rates

Calculation methods

The billing logic is currently undefined.



Gap 4: Damage Charging Methodology

The requirement states:

damage charges

However it does not define:

Estimated repair cost

Actual repair cost

Standard damage schedules

Insurance/LDW interaction

This is a major financial decision area.



Gap 5: Partial Returns

The requirement assumes equipment is returned.

However many agreements involve:

Partial returns

Staggered returns

Multi-unit returns

The handling of these scenarios is undefined.



Gap 6: Return Approval Process

The requirement does not specify whether returns require review or approval before final billing is generated.



Product & Screen Implications

Based on current understanding, a Return Processing screen may require:

Return Information

Field

Purpose

Return Number

Return transaction identifier

Agreement Number

Source rental agreement

Return Date

Actual return date

Return Time

Actual return time

Returned Location

Return destination

Return Status

Return lifecycle tracking



Usage Information

Field

Purpose

Delivery Meter Reading

Baseline reading

Return Meter Reading

Current reading

Usage Difference

Consumption calculation

Overage Amount

Additional billable usage



Charge Assessment

Field

Purpose

Rental Charges

Final rental calculation

Fuel Charges

Fuel recovery

Cleaning Charges

Cleaning assessment

Damage Charges

Repair-related costs

Total Adjustments

Additional charges



Condition Assessment

Field

Purpose

Equipment Condition

Return condition

Damage Notes

Damage description

Return Photos

Supporting evidence

Inspector

Inspection owner



Key Business Decisions Required

Decision 1

What officially determines the rental end date?

Possible options:

Return Arrival

Return Inspection Completion

Off-Rent Date

This directly impacts billing.



Decision 2

How should meter overages be calculated?

Business rules are currently missing.



Decision 3

Should damage charges be estimated immediately or after repair assessment?

This significantly affects invoicing.



Decision 4

How should LDW and Insurance impact damage recovery?

This requirement has a strong dependency on Insurance & LDW functionality.



Decision 5

Can equipment be partially returned against an active agreement?

A common rental scenario requiring clear rules.



Decision 6

Should final invoices be generated immediately after return processing or after inspection completion?



Product Risks & Ambiguities

Risk 1: Undefined Damage Assessment Process

The requirement includes damage charges but does not define the process for determining those charges.

This may create billing disputes.



Risk 2: Off-Rent vs Return Ambiguity

The relationship between Off-Rent and Return Processing is not currently defined.

This may create conflicting rental end dates.



Risk 3: Usage Billing Complexity

Meter-based billing introduces dependencies on:

Delivery Meter Readings

Rental Pricing Rules

Overage Calculations

All three must remain synchronized.



Risk 4: Return Condition Evidence

The requirement references damage charges but does not explicitly require photographs or inspection evidence.

This may weaken dispute resolution capabilities.



BRD Build Inputs

This requirement will likely generate dedicated BRD sections for:

Return Processing

Equipment Return Capture

Meter Reading Management

Overage Calculation Rules

Fuel Charge Assessment

Cleaning Charge Assessment

Damage Assessment Process

Return Inspection Workflow

Partial Return Handling

Return Status Lifecycle

Return-to-Billing Integration



Discovery Conclusion

The Rental Return Process is not simply the operational act of receiving equipment back into inventory. It is the process through which the rental company determines the final financial outcome of the rental transaction.

The most critical discovery areas are:

Return inspection workflow.

Meter overage calculation rules.

Damage assessment methodology.

Insurance and LDW interaction.

Off-Rent versus Return processing.

Partial return scenarios.

Final invoice generation timing.

Until these decisions are clarified, the requirement establishes the desired business outcome but does not fully define how financial adjustments, inspections, and rental closure should operate within the platform.