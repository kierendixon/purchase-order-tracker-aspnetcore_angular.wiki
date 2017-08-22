## Shipments Overview
The Shipments section is where you maintain shipment details, such as the delivery address, estimated time of arrival (ETA), and status. To navigate to the Shipments section click on the *Shipments* link in the top navigation bar.

### Shipments - Inquiry
The Inquiry page displays a report of the shipments in the system.

There are four types of inquiries you can select from:
* All Shipments - every shipment that exists in the system.
* For Delivery Today - shipments with an ETA of today.
* Delayed - shipments with an ETA in the past.
* Delayed More Than 7 Days - shipments with an ETA more than 7 days in the past.

If more shipments are available than can be shown on a single page they can be viewed by paging through the pages at the bottom-right of the report.

Clicking on a shipment Id navigates to the Edit page.

![](https://github.com/kierendixon/purchase-order-tracker-aspnetcore_angular/blob/master/docs/User%20Guide/Shipments/inquiry.png)

### Shipments - Create
To create a new shipment click on the *Create New* link in the left navigation menu, which will open the create form. Populate the form and click on the Create button.

![](https://github.com/kierendixon/purchase-order-tracker-aspnetcore_angular/blob/master/docs/User%20Guide/Shipments/create-shipment.png)

### Shipments - Edit
To edit a shipment select a shipment from the inquiry page. 

The Edit page includes a number of buttons:
 * Save - saves changes to the shipment made in the edit form
 * Delete - deletes the shipment
 * Cancel - returns to the shipments main page
 * Update Status - status update buttons are used to transition a shipment to a new status. See the *Update Status* section for additional details.

![](https://github.com/kierendixon/purchase-order-tracker-aspnetcore_angular/blob/master/docs/User%20Guide/Shipments/edit-shipment.png)

## Update Status
The status of a shipment is controlled by a state machine. The Edit page dynamically displays Update Status buttons based on the current status and the allowed transitions.

![](https://github.com/kierendixon/purchase-order-tracker-aspnetcore_angular/blob/master/docs/User%20Guide/Shipments/ShipmentStatus%20-%20State%20Machine.png)