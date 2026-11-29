# Apex Learning Examples

A collection of Salesforce Apex code examples covering common development concepts, business logic, and integrations.

This repository is intended to help Salesforce developers understand Apex through practical examples and reusable coding patterns.

## What You'll Find

### 1. Apex Collections
Examples demonstrating:
- List, Set, and Map operations.
- Adding, removing, sorting, and updating collection elements.
- Finding common elements between collections.
- Removing duplicate values.
- Rotating list elements.

**Relevant classes:** `Collections.cls`, `Common.cls`, `removeDuplicates.cls`, `rotateElement.cls`

### 2. SOQL and SOSL / Data Operations
Examples covering:
- SOQL queries and filtering.
- Aggregate functions such as COUNT, SUM, MIN, MAX, and AVG.
- Relationship queries.
- Insert, Update, Delete, Undelete operations.
- Database methods and partial-success DML.
- Savepoints and transaction rollback.

**Relevant classes:** `soqlQueries.cls`, `dmlAssignment.cls`, `accountQuery.cls`

### 3. Apex Controllers and LWC Integration
Examples demonstrating how Apex communicates with Lightning Web Components.

Topics include:
- Fetching Account and Contact records.
- Searching records using dynamic input.
- Returning data through `@AuraEnabled` methods.
- Using cacheable Apex methods.
- Creating and updating Salesforce records.
- Building lookup functionality.

**Relevant classes:** `AccountController.cls`, `AccountController1.cls`, `AccountControllerApex.cls`, `ContactController.cls`, `LwcLookupController.cls`, `DescribeObjectHelper.cls`

### 4. Triggers and Trigger Helper Classes
Examples covering common Salesforce automation scenarios:
- Creating related Opportunities when Accounts are created.
- Preventing deletion based on related records.
- Updating Account fields based on Opportunity values.
- Lead conversion logic.
- Duplicate Opportunity handling.
- Opportunity validation examples.
- Trigger recursion control patterns.

**Relevant classes:** `accountTriggerHelper.cls`, `ques2TriggerHelper.cls`, `recursiveTriggerHandler.cls`, `triggerTestClass.cls`

### 5. Salesforce REST API Examples
Examples of custom REST endpoints using Apex REST annotations.

Included examples cover:
- Retrieving Account records through GET requests.
- Creating Account records using POST requests.
- Creating Lead records from JSON request bodies.
- Retrieving record information using request headers.

**Relevant classes:** `fetchAccount.cls`, `accountManagementAPI.cls`, `createLeadAPI.cls`, `getNameIdAPI.cls`

### 6. External Integrations
Examples demonstrating Salesforce callouts and external API communication.

Included examples:
- Google Sheets integration using an HTTP callout and Named Credential.
- External location lookup API integration.
- Currency conversion API callout examples.

**Relevant classes:** `GoogleSheetApi.cls`, `ZomatoClass.cls`, `currencyConverterAPI.cls`

### 7. Visualforce and PDF Generation
Examples demonstrating:
- Passing parameters to Visualforce pages.
- Generating PDF content.
- Saving generated PDF files as Salesforce Attachments.

**Relevant classes:** `DisplayPDFController.cls`, `DisplayRichTextHelper.cls`

## Getting Started

### Prerequisites

- A Salesforce Developer Edition or Sandbox org.
- Basic understanding of Salesforce objects and Apex.
- Salesforce Developer Console or Visual Studio Code with Salesforce CLI.

### Using the Examples

1. Clone this repository.
2. Review the Apex class you want to explore.
3. Check whether the example requires custom objects, fields, Visualforce pages, or external configuration.
4. Deploy the required metadata to your Salesforce development org.
5. Execute the relevant methods or test classes.

Example:

```apex
// Explore Apex List operations
Collections.listMethods();

// Explore Set operations
Collections.setMethods();

// Explore Map operations
Collections.mapMethods();

// Explore duplicate removal
removeDuplicates.removeDuplicateMethod();
```

## Important Notes

- These examples are primarily intended for learning and reference.
- Some classes depend on custom Salesforce objects and fields.
- External integration examples require additional configuration.
- Review and test the code in a sandbox before using it in another environment.
- Do not store API keys, access tokens, or other credentials directly in Apex code. Use Salesforce Named Credentials and secure configuration instead.
- Not every example has been independently validated against a current Salesforce org.

## Contributing

Contributions and suggestions are welcome.

You can contribute by:
- Improving existing Apex examples.
- Adding missing test coverage.
- Improving code readability and documentation.
- Sharing new Salesforce development examples.
- Reporting issues and suggesting improvements.

Please open an issue or submit a pull request with your proposed changes.

## Maintainer

Avichal Mishra

GitHub: https://github.com/avichalcs