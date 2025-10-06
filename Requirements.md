# Requirements

## Functional Requirements
- Each instance of the application serves a single community with a single
owner.
- The owner can assign administration privileges to community members.
- Users can create an account via an identity provider determined by the
platform owner (School, company, community email or no restrictions).
- Each user should have the following public information available: Full name,
a photo of themselves, a short biography and interests. 
- Authenticated users can create "Offers" or "Needs" with the following 
information:
Title, description, estimated time in hours and user-defined tags.
- The platform should provide a searching and filtering mechanism utilising 
tags, time range, status or location.
- Time is the currency within the application. Every transaction transfer time 
from the consumer to the provider. If a transaction includes multiple people, 
providers receive a single instance of the transfer.
- Accounts start with a base amount to spend.
- Admins have a dedicated user interface that can flag entries, suspend users
and view all transactions.
- Offers should have a negotiation system similar to forum threads, where people
can discuss the offers and needs.
- Participants of the needs and offers or their negotiations should receive 
an email.

## Non-Functional Requirements
- Application should be able to serve its users under the resource limitations of 
the cheapest solution provided by most cloud providers (Single core, 500MB RAM). 
- Time transaction should be ACID-compliant.
- Application should be able to respond to over 1000 concurrent users.
- Application should provide binaries to self-host.
- Instances should use a dedicated DB, such as a SQLite instance, to prevent
latency.
- The application should only require minimal personally-identifiable data to 
be GDPR compliant.
- Application should be developed along with unit and integration tests.
Merge requests must be verified by such tests in deployment pipelines.
- Application should expose API endpoints to observability platforms such as
Prometheus. 
- Application should perform automatic backups.
- Application should generate rich bug reports with optional telemetry data.

## Elicitation Questionnaires
- How do service providers receive feedback after the event is completed?
- Is there a mechanism for non-administrations to block/suspend a malicious
account?
