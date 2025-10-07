# Requirements

- **Instance**: A single node run by a community such as schools.
- **Owner**: Maintainer of an instance.
- **Visitor**: Non-registered user.
- **User**: Registered user.
- **Offer**: An activity posted by a user. An offer contains
title, description, estimated time in hours and user-defined tags.
- **Activity**: A real-time event with one or more people.
- **Participation Request**: Request to attend an activity.
- **Negotiation**: A private chat room to discuss event details.


## Functional Requirements

- Each instance of the application shall serve to a single community with a 
single owner.
- The owner can assign administration privileges to community members.
- Visitors of the application must create an account to participate.
- Users must have the following public information available: Full name,
a photo of themselves, a short biography and interests. 
- Users shall be able to post "Offers" to the platform.
- Users shall be able to search and filter utilising tags, time range, status 
or location to find Offers.
- Upon an completion of an activity, the system shall reduce time resource of 
participants while increasing the resource of the provider with the amount
declared in the offer.
- New accounts shall start with a base amount to spend.
- Offers shall provide a publicly available communication thread.
- Users shall send participation request to the offers to attend.
- The provider shall be able to approve or reject the participation request.
- The offer shall provide a private chat room called negotiation to discuss the 
details of the activity to provider and participants upon approval of the provider.
- Provider shall be able to change the event details such as date.
- Participants shall be able to cancel participation before the activity.
- Users with over 10 hours stored shall not be able to create any offers.
- At the end of an event, participants shall be able to review the activity 
using 
the following ratings: Not Delivered/ Under Delivered/ Delivered/ Over Delivered
- Users shall be able to add comments and tags to the review.
- Administration shall be able to flag offers.
- Administration shall be able to suspend users.
- Administration shall be able to view all time transactions. 
- The system shall notify participants and providers about changes and updates
in negotiations threads.

## Non-Functional Requirements

- Application shall be able to serve its users under the resource limitations 
of the cheapest solution provided by most cloud providers (Single core, 500MB 
RAM). 
- Time transaction shall be ACID-compliant.
- Application shall be able to respond to over 1000 concurrent users.
- Application shall support self-hosting.
- The application shall require minimal personally-identifiable data to 
be GDPR compliant.
- Application shall be developed along with unit and integration tests.
- Application shall perform automatic backups.
- Application shall generate rich bug reports with optional telemetry data.
