# Automated Network Request Management in ServiceNow

This project documents a ServiceNow self-service catalog for network-related requests. The workflow captures requests, routes them for approval and fulfillment, and sends status notifications. Optional infrastructure orchestration is part of the documented design.

## Project materials

- [Workflow demonstration video](Demo%20Link%20%281%29.mp4). Open or download the MP4 from GitHub.
- [Project documentation PDF](SI-31235-1757496031.pdf).

## Workflow

- Catalog items and dynamic forms capture the request details.
- Approval and task assignment depend on the request type and sensitivity.
- Requesters and technicians receive status updates and notifications.
- Reports track request volume, resolution time, and SLA adherence.

## Deployment and validation

The repository contains the recording and documentation. The ServiceNow catalog records, flows or workflows, roles, and application packages are maintained in the original instance. There is no repository build command, environment file, or Render or Vercel target.

An authorized instance owner can provide an application package or [publish the application to an update set](https://www.servicenow.com/docs/r/application-development/t_PublishApplicationsToAnUpdateSet.html). Use a nonproduction ServiceNow instance to review dependencies and confirm that the catalog item appears for an authorized requester. Submit a sample request with test accounts and verify approval routing, task assignment, notifications, and status changes. Validate any optional orchestration separately with a sandbox connection.
