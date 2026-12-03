---
title: Managing a case
type: docs
weight: 3
prev: create-case
next: close-case
---

Once a case has been created (usually via the Tenant Intake process described
in [Creating a case](create-case)), you can manage the case using the case
detail page. Each case has its own case detail page. You can think of this as
the home page for the TAHO process for a specific tenant.

## What is a case?

Before we look at this page, let's take a step back and talk about what a case
is in the TAHO CRM.

A case is the container for the entire process of supporting a tenant who is
experiencing harassment. We use the case to keep track of all of the
information that pertains to the tenant's TAHO experience, including:

- The identity of the tenant, CBO case coordinator, building where the
  harassment occurred, landlord and other property managers, LAHD staff, and
  other people or organizations
- Events and activities that occur during the process of investigating,
  reporting, and remediating harassment. These includes:
  - Support services provided by TAHO staff to tenants with evidence-gathering,
    complaint filing, and other forms of support
  - Actions taken by LAHD, including communications with the tenant or TAHO
    staff and enforcement actions against the landlord
  - Actions taken by the landlords
  - Other events like displacement/eviction of the tenant
- Important information like the LAHD case number of the TAHO complaint

Cases are helpful because they allow us to view the history of an tenant's
entire TAHO experience in one place. They also allow us to report on TAHO
accurately and effectively. Our ability to track outcomes for tenants.

## Accessing cases

There are multiple ways to search for cases in the TAHO CRM.

You can find a list of cases by going to the **Cases** menu in the menu bar at
the top of the TAHO CRM.

![cases-menu](/img/cases-menu.jpg)

- **My Cases** will show a list of cases for which you are listed as the
  Service Team Member
- **All Cases** shows a list of all of the cases

Both lists allow you to filter by attributes like the case status and
household.

The **My Cases** list is also available as a dashlet for the CRM home page. To
learn how to set this up, read the [dashboard setup
guide](/getting-started/dashboard-setup).

You can also find a case for a particular tenant from the [Tenants
page](/contacts-cases/tenants). Search for the tenant, then click Show Cases on
the tenant's row in the table at the bottom of the screen, then click the case
name to open it.

![tenant-page-case](/img/tenant-page-case.jpg)

## Case detail page

The case detail page is the home page for a tenant's TAHO case.

![case-detail-1](/img/case-detail-1.jpg)

| #   | Element           | Description                                                                                                                       |
| --- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Household Name    | The household this case belongs to                                                                                                |
| 2   | LAHD Case Number  | LAHD's case number for this case. Populated when a [TAHO Complaint Filing](/activities/taho-complaint-filing) activity is logged. |
| 3   | Case Status       | Internal status of this case. See below for more info.                                                                            |
| 4   | Case Stages       | Progress indicator showing the key events that have occurred for the case.                                                        |
| 5   | Activities        | Buttons that allow you to log activities to the case or request to close the case.                                                |
| 6   | Household Members | The tenants who are a member of the household this case belongs to.                                                               |
| 7   | Case Roles        | Ohter individuals or entities (staff member, landlord, building, LAHD investigator) associated with this case                     |

![case-detail-2](/img/case-detail-2.jpg)

| #   | Element          | Description                                                              |
| --- | ---------------- | ------------------------------------------------------------------------ |
| 8   | Evidence         | Evidence that has been gathered for this case (via Evidence activities). |
| 9   | Activity History | List of all of the activities that have occurred on this case.           |

## Case stages

The case stages indicators give you a quick look into what has happened on the
case. It shows the major events in a TAHO case. The circle will be filled in
green when the corresponding activity has been completed for the case.

| Stage          | Description                                                                                                          |
| -------------- | -------------------------------------------------------------------------------------------------------------------- |
| Open Case      | Initial case creation.                                                                                               |
| Tenant Intake  | Intake activity in which CBO staff fill out the Tenant Intake form. For more info, see [Creating cases](create-case) |
| Demand Letter  | Demand letter from the tenant to the landlord. Expected to be sent prior to filing a TAHO complaint with LAHD.       |
| TAHO Complaint | Filing of a TAHO complaint with LAHD                                                                                 |
| Case Closed    | Case closure. There are many reasons why a case may be closed (see Case Status section below)                        |

## Case status

| Status      | Description                                                                                |
| ----------- | ------------------------------------------------------------------------------------------ |
| New         | Status for cases that have been created but don't have a completed tenant intake activity. |
| In Progress | For cases that are currently open and active.                                              |
| Paused      | For cases that are inactive (e.g. because the tenant will be unavailable for some time)    |
| Closed      | Cases that are finished. For more information, see [Closing a case](close-case)            |

## Case roles

Case Roles allow the case to be linked to the various people or entities that are related to the case.

| Role                | Contact Type   | Description                                                                                                              |
| ------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Service Team Member | CBO Staff      | CBO staff member that manages this case                                                                                  |
| Building            | Bulding        | The building where the harassment ocurred                                                                                |
| LAHD Investigator   | LAHD Staff     | Investigator assigned to the case by LAHD                                                                                |
| Landlord            | Property Agent | The individual / organization most responsible for the harassment. May be the same contact as Owner and Property Manager |
| Owner               | Property Agent | Owner of the property                                                                                                    |
| Property Manager    | Property Agent | Property management company for the property.                                                                            |

## Activities

A case can contain many types of activities. There is a different activity type for everything that can happen in a TAHO case.

Detailed documentation on activities by type can be found in [Activities](/activities)

## Activity types

| Activity Type             | Description                                                                                             | Log when...                                                                                                                                                     |
| ------------------------- | ------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tenant Intake             | Starts a TAHO case, setting up the case roles and recording initial information about harassment        | Opening a new case                                                                                                                                              |
| Log Evidence              | Documents evidence gathered about harassment                                                            | Supporting a tenant with evidence-gathering or learning about the harassment                                                                                    |
| LAHD Communication        | Interactions with LAHD                                                                                  | LAHD communicates or interacts with the tenant                                                                                                                  |
| General Tenant Support    | General support for tenants by TAHO staff                                                               | Providing support to a tenant that doesn't clearly fit into another activity type.                                                                              |
| Case Note                 | General note on the tenant's case.                                                                      | You need to add a note to the case that wasn't an interaction with the tenant or other activity type.                                                           |
| Outbound Referral         | Referral to Stay Housed LA or other services                                                            | You recommended that the tenant reach out to SHLA, an legal service provider, or a city or county service.                                                      |
| Tenant Check-In           | Check in with a tenant after a period of inactivity                                                     | You're checking to see how the tenant is doing, and other activity types don't apply                                                                            |
| Tenant Move Out           | Tenant moved out of their home                                                                          | The tenant moved out of their home                                                                                                                              |
| LAHD Escalation           | Flags the case for escatlation to LAHD                                                                  | You want the case to be highlighted in the biweekly LAHD office hours. For example, if the LAHD investigator is not responding or you are waiting on an update. |
| Demand Letter to Landlord | Tenant demand letter sent to the landlord                                                               | The tenant sent a demand letter to the landlord.                                                                                                                |
| TAHO Complaint Filing     | Filing of TAHO complaint with LAHD                                                                      | You or the tenant filed a TAHO complaint with LAHD                                                                                                              |
| LAHD Complaint Decision   | LAHD rendered a final decision on the TAHO complaint                                                    | LAHD informs you or the tenant about whether they believe there is harassment                                                                                   |
| LAHD TAHO Referral        | LAHD referred the case to the LAHD TAHO team                                                            | LAHD informs you or the tenant that the I&E team has referred the case to the TAHO team.                                                                        |
| LAHD Enforcement Action   | LAHD takes an enforcement action against the landlord (warning letter, fine, referral to City Attorney) | LAHD takes some action to try to compel the landlord to cease harassment                                                                                        |
| Code Complaint Filing     | Filing of a code complaint with LAHD                                                                    | You or the tenant file a code complaint with LAHD                                                                                                               |
| LAHD Code Inspection      | LAHD performed a code inspection at the tenant's home                                                   | A code inspection occurs                                                                                                                                        |
| Violation Corrected       | A violation (RSO, TAHO, code, or JCO) is corrected **according to LAHD**                                | LAHD informs you or the tenant that a violation has been corrected by the landlord                                                                              |
