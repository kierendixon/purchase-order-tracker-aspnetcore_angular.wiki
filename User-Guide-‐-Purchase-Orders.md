## Purchase Orders Overview
The Purchase Orders section is where you manage purchase order, which is at the heart of the Purchase Order Tracker. To navigate to the Purchase Orders section click on the *Purchase Orders* link in the top navigation bar.

### Purchase Orders - Inquiry
The Inquiry page displays a report of the purchase orders in the system.

There are five types of inquiries you can select from:
* Open Orders - purchase orders which are not delivered or cancelled.
* All Orders - every purchase order that exists in the system.
* For Delivery Today - purchase orders assigned to a shipment with an ETA of today.
* Delayed - purchase orders assigned to a shipment with an ETA in the past.
* Delayed More Than 7 Days - purchase orders assigned to a shipment with an ETA more than 7 days in the past.

If more purchase orders are available than can be shown on a single page they can be viewed by paging through the pages at the bottom-right of the report.

Clicking on a purchase order Id navigates to the Edit page.

Clicking on the line items link navigates to the Edit Line Items page.

![](https://github.com/kierendixon/purchase-order-tracker-aspnetcore_angular/blob/master/docs/User%20Guide/Purchase%20Orders/inquiry.png)

### Purchase Orders - Create
To create a new purchase order click on the *Create New* link in the left navigation menu, which will open the create form. Populate the form and click on the Create button.

![](https://github.com/kierendixon/purchase-order-tracker-aspnetcore_angular/blob/master/docs/User%20Guide/Purchase%20Orders/create-purchase-order.png)

### Purchase Orders - Edit
To edit a purchase order select a purchase order from the inquiry page. 

The Edit page includes a number of buttons:
 * Save - saves changes made to the purchase order.
 * Edit Line Items - navigates to the Edit Line Items page.
 * Delete - deletes the purchase order.
 * Back - returns to the purchase orders main page.
 * Update Status - status update buttons are used to transition a purchase order to a new status. See the *Update Status* section for additional details.

![](https://github.com/kierendixon/purchase-order-tracker-aspnetcore_angular/blob/master/docs/User%20Guide/Purchase%20Orders/edit-purchase-order.png)

## Update Status
The status of a purchase order is controlled by a state machine. The Edit page dynamically displays Update Status buttons based on the current status and the allowed transitions. Transitioning to Shipped or Delivered can only be performed by updating the associated shipment to this status.

![](https://github.com/kierendixon/purchase-order-tracker-aspnetcore_angular/blob/master/docs/User%20Guide/Purchase%20Orders/PurchaseOrderStatus%20-%20State%20Machine.png)

### Purchase Orders - Edit Line Items
The Edit Line Items page provides functionality to manage the line items of a purchase order.

* Create - to create a new line item click on theCreate New Line button to display the create form. Populate the form and click on the Create button.
* Delete - to delete a line item click on its Delete button.
* Update - to update a line item modify the line item details and then click on the Update button to save your changes.

![](https://github.com/kierendixon/purchase-order-tracker-aspnetcore_angular/blob/master/docs/User%20Guide/Purchase%20Orders/edit-line-items.png)
![](https://github.com/kierendixon/purchase-order-tracker-aspnetcore_angular/blob/master/docs/User%20Guide/Purchase%20Orders/create-line-item.png)
